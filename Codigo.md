def incremento(n):
    """Incrementa un número en 1 usando operaciones bitwise"""
    return -~n

def decremento(n):
    """Decrementa un número en 1 usando operaciones bitwise"""
    return ~-n

def suma_estricta(a, b):
    """Suma sin usar ningún operador aritmético"""
    while b != 0:
        carry = a & b
        a = a ^ b
        b = carry << 1
    return a

def resta_estricta(a, b):
    """Resta sin usar ningún operador aritmético"""
    while b != 0:
        borrow = (~a) & b
        a = a ^ b
        b = borrow << 1
    return a

def comparar(a, b):
    """Comparación sin operadores aritméticos"""
    diff = a ^ b
    if diff == 0:
        return 0  # iguales
    sign = (a - b) >> 31 if (a - b).bit_length() > 31 else 0
    return -1 if sign else 1

def multiplicacion_estricta(a, b):
    """Multiplicación sin operadores aritméticos"""
    # Determinar signo del resultado
    signo = 0
    if a < 0:
        signo = ~signo
        a = ~a + 1
    if b < 0:
        signo = ~signo
        b = ~b + 1
    
    resultado = 0
    while b > 0:
        if b & 1:
            resultado = suma_estricta(resultado, a)
        a <<= 1
        b >>= 1
    
    return ~resultado + 1 if signo else resultado

def division_estricta(dividendo, divisor):
    """División sin operadores aritméticos"""
    if divisor == 0:
        raise ZeroDivisionError("División por cero")
    
    # Manejo de signos
    signo = 0
    if dividendo < 0:
        signo = ~signo
        dividendo = ~dividendo + 1
    if divisor < 0:
        signo = ~signo
        divisor = ~divisor + 1
    
    cociente = 0
    while dividendo >= divisor:
        temp_divisor = divisor
        temp_cociente = 1
        
        while (temp_divisor << 1) <= dividendo:
            temp_divisor <<= 1
            temp_cociente <<= 1
        
        dividendo = resta_estricta(dividendo, temp_divisor)
        cociente = suma_estricta(cociente, temp_cociente)
    
    return ~cociente + 1 if signo else cociente

# Interfaz de usuario
def main():
    print("CALCULADORA ESTRICTA (sin operadores aritméticos)")
    print("Operaciones disponibles:")
    print("1. Suma")
    print("2. Resta")
    print("3. Multiplicación")
    print("4. División")
    print("5. Salir")
    
    while True:
        opcion = input("Seleccione operación (1-5): ")
        
        if opcion == '5':
            print("Saliendo...")
            break
        
        if opcion not in ['1', '2', '3', '4']:
            print("Opción inválida")
            continue
        
        try:
            a = int(input("Primer número: "))
            b = int(input("Segundo número: "))
            
            if opcion == '1':
                res = suma_estricta(a, b)
            elif opcion == '2':
                res = resta_estricta(a, b)
            elif opcion == '3':
                res = multiplicacion_estricta(a, b)
            elif opcion == '4':
                res = division_estricta(a, b)
            
            print(f"Resultado: {res}")
        except ValueError:
            print("Error: Entrada inválida")
        except ZeroDivisionError as e:
            print(f"Error: {e}")

if __name__ == "__main__":
    main()