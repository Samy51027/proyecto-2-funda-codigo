# proyecto-2-funda-codigo
# --- StrangerTEC Morse Translator - Ver 3.1 (Proyecto II) ---
import machine
from machine import Pin
import time
import random

# --- Configuración de Hardware (Proyecto I) ---
AR = Pin(17, Pin.OUT)   
CLK = Pin(16, Pin.OUT)  
boton = Pin(10, Pin.IN, Pin.PULL_UP)
BUZZER = Pin(11, Pin.OUT)

FILA_1 = Pin(14, Pin.OUT) 
FILA_2 = Pin(15, Pin.OUT) 
FILA_3 = Pin(18, Pin.OUT) 

# --- NUEVA Configuración de Hardware (Proyecto II) ---
# 1. Switch para habilitar/deshabilitar el circuito incrementador
SWITCH_INCREMENTADOR = Pin(12, Pin.IN, Pin.PULL_UP) # Cambia el pin si usas otro

# 2. Pines de salida física de los 4 bits ASCII hacia el circuito de compuertas
# Bit 3 es el Más Significativo (MSB) y Bit 0 es el Menos Significativo (LSB)
BIT_OUT_0 = Pin(2, Pin.OUT) # LSB (Envía al sumador)
BIT_OUT_1 = Pin(3, Pin.OUT)
BIT_OUT_2 = Pin(4, Pin.OUT)
BIT_OUT_3 = Pin(5, Pin.OUT) # MSB (Envía al sumador)

# --- Diccionarios ---
morse_map = {
    "A": ".-",   "B": "-...", "C": "-.-.", "D": "-..",  "E": ".",
    "F": "..-.", "G": "--.",  "H": "....", "I": "..",   "J": ".---",
    "K": "-.-",  "L": ".-..", "M": "--",   "N": "-.",   "O": "---",
    "P": ".--.", "Q": "--.-", "R": ".-.",  "S": "...",  "T": "-",
    "U": "..-",  "V": "...-", "W": ".--",  "X": "-..-", "Y": "-.--",
    "Z": "--..", "0": "-----", "1": ".----", "2": "..---", "3": "...--",
    "4": "....-", "5": ".....", "6": "-....", "7": "--...", "8": "---..",
    "9": "----.", "-": "-...-", "+": ".-.-."
}
morse_inv = {v: k for k, v in morse_map.items()}

F1, F2, F3 = "ACEGIKMOQSUWY", "BDFHJLNPRTVXZ", "0123456789-+"

col_map = {
    "A":1, "B":1, "0":1, "C":2, "D":2, "1":2, "E":3, "F":3, "2":3,
    "G":4, "H":4, "3":4, "I":5, "J":5, "4":5, "K":6, "L":6, "5":6,
    "M":7, "N":7, "6":7, "O":8, "P":8, "7":8, "Q":9, "R":9, "8":9,
    "S":10, "T":10, "9":10, "U":11, "V":11, "-":11, "W":12, "X":12, "+":12,
    "Y":13, "Z":13
}

# --- Lista de Palabras Reto ---
palabras_reto = ["HOLA", "SOS", "PICO", "RADIO", "LUZ", "CASA", "MORSE", "NODO", "BIT", "TECLA"]

# --- Funciones de Control ---

def enviar_bits(col_num):
    secuencia = [0] * 16
    if 1 <= col_num <= 16:
        secuencia[16 - col_num] = 1 
    for bit in secuencia:
        AR.value(bit)
        CLK.value(1)
        CLK.value(0)

def limpiar():
    FILA_1.value(0); FILA_2.value(0); FILA_3.value(0)
    BUZZER.value(0)
    enviar_bits(0)
    # Limpiamos salidas al sumador por seguridad
    BIT_OUT_0.value(0); BIT_OUT_1.value(0); BIT_OUT_2.value(0); BIT_OUT_3.value(0)

def activar_led(char):
    """Enciende ÚNICAMENTE el LED del caracter indicado."""
    if char in col_map:
        limpiar() 
        enviar_bits(col_map[char])
        if char in F1: FILA_1.value(1)
        elif char in F2: FILA_2.value(1)
        elif char in F3: FILA_3.value(1)

def sonido_feedback(tipo):
    if tipo == "exito":
        for _ in range(2):
            BUZZER.value(1); time.sleep(0.05); BUZZER.value(0); time.sleep(0.05)
    else:
        BUZZER.value(1); time.sleep(0.4); BUZZER.value(0)

# --- NUEVA FUNCIÓN: Procesamiento Físico de Bits ASCII (Proyecto II) ---
def procesar_incrementador_fisico(char):
    """Obtiene el ASCII, extrae los 4 LSB y los inyecta al circuito de compuertas."""
    # Verificar si el switch físico está activado (asumiendo Pull-Up, 0 = activado)
    if SWITCH_INCREMENTADOR.value() == 0: 
        ascii_val = ord(char) # Obtiene el valor numérico ASCII
        # Extraer los 4 bits menos significativos utilizando una máscara binaria (0x0F)
        4_lsb = ascii_val & 0x0F 
        
        # Separar los bits de forma individual para enviarlos por los pines GPIO
        bit0 = (4_lsb >> 0) & 1
        bit1 = (4_lsb >> 1) & 1
        bit2 = (4_lsb >> 2) & 1
        bit3 = (4_lsb >> 3) & 1
        
        # Escribir los estados directamente a los pines conectados a tu protoboard
        BIT_OUT_0.value(bit0)
        BIT_OUT_1.value(bit1)
        BIT_OUT_2.value(bit2)
        BIT_OUT_3.value(bit3)
        
        print(f"\n[SUMADOR ACTIVO] Caracter: '{char}' -> ASCII: {ascii_val} -> 4 LSB enviados: {bit3}{bit2}{bit1}{bit0}")
        # NOTA PARA SOFTWARE (PC): En tu script de comunicación por Sockets/Internet, 
        # debes enviar este 'ascii_val' o '4_lsb' hacia la computadora para la interfaz gráfica.
    else:
        print("\n[SUMADOR INACTIVO] El switch se encuentra apagado.")
        # Aseguramos que las entradas físicas al circuito queden en bajo
        BIT_OUT_0.value(0); BIT_OUT_1.value(0); BIT_OUT_2.value(0); BIT_OUT_3.value(0)

def leer_morse():
    codigo = ""
    while True:
        if boton.value() == 0:
            BUZZER.value(1)
            inicio = time.ticks_ms()
            while boton.value() == 0: time.sleep_ms(5)
            BUZZER.value(0)
            duracion = time.ticks_diff(time.ticks_ms(), inicio)
            if duracion < 50: continue
            
            simbolo = "." if duracion < 400 else "-"
            codigo += simbolo
            print(simbolo, end="")
            time.sleep_ms(100)
            
            inicio_silencio = time.ticks_ms()
            while boton.value() == 1:
                if time.ticks_diff(time.ticks_ms(), inicio_silencio) > 1500:
                    return codigo
                time.sleep_ms(10)

# --- Modo Juego Controlado ---

def jugar_palabra():
    palabra = random.choice(palabras_reto)
    print(f"\n>>> PALABRA A ESCRIBIR: {palabra} <<<")
    
    for letra in palabra:
        acierto = False
        print(f"\nLetra actual: {letra}")
        
        while not acierto:
            activar_led(letra) 
            
            intento = leer_morse()
            traduccion = morse_inv.get(intento, "?")
            
            if traduccion == letra:
                print(f" ¡Bien! ({letra})")
                sonido_feedback("exito")
                
                # --- Ejecución de la lógica del Proyecto II ---
                procesar_incrementador_fisico(letra)
                
                limpiar() 
                time.sleep(0.4)
                acierto = True
            else:
                print(f" Error: pusiste '{traduccion}'. Intenta la '{letra}' otra vez.")
                sonido_feedback("error")
                for _ in range(2):
                    activar_led(letra); time.sleep(0.2); limpiar(); time.sleep(0.2)

    print(f"\n--- ¡PALABRA '{palabra}' COMPLETADA! ---")
    for i in range(1, 14):
        enviar_bits(i)
        FILA_1.value(1); FILA_2.value(1); FILA_3.value(1)
        time.sleep(0.05)
    limpiar()

# --- Main ---
def main():
    limpiar()
    print("=== STRANGERTEC MORSE TRANSLATOR VER 3.1 ===")
    print("Pulsa el botón físico para iniciar una palabra de prueba.")
    
    while True:
        if boton.value() == 0:
            time.sleep(0.5)
            jugar_palabra()
            print("\nPresiona el botón para generar otro reto...")
        time.sleep_ms(100)

if __name__ == "__main__":
    main()
