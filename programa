import math

def calcular_raiz_cuadrada():
    try:
        # Solicitar número al usuario
        numero = float(input("Ingrese un número para calcular su raíz cuadrada: "))
        
        # Verificar si el número es negativo
        if numero < 0:
            print("Error: No se puede calcular la raíz cuadrada de un número negativo.")
            return
        
        # Calcular raíz cuadrada
        raiz = math.sqrt(numero)
        
        # Mostrar resultado
        print(f"La raíz cuadrada de {numero} es: {raiz}")
        print(f"Resultado redondeado a 2 decimales: {raiz:.2f}")
        
    except ValueError:
        print("Error: Por favor ingrese un número válido.")
    except Exception as e:
        print(f"Ocurrió un error: {e}")

# Ejecutar el programa
if __name__ == "__main__":
    calcular_raiz_cuadrada()
