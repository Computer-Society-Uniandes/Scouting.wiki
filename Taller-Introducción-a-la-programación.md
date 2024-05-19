### Link de la presentación: [Presentación en Canva](https://www.canva.com/design/DAF24G213eY/vcTobgTSJvWYsVq-qE5mrQ/edit)

### Documentación de Diapositivas:

1. **Presentación del Equipo: Somos CS IEEE Uniandes**
2. **El Desafío del Problema:**
    - Se ve sencillo, pero ¿qué sucede con muchas barras?
    - La solución radica en un algoritmo.
    - Expresión matemática de los pasos.
    - ¿Cómo enfrentarse a 500 barras?
    - La capacidad del cerebro humano para detectar patrones simples.
    - Creación del proceso: Algoritmo y su expresión matemática.
3. **La Necesidad de una Regla:**
    - Imaginemos 600 puntos.
    - Algoritmo de mapas en la navegación GPS (Dijkstra).
    - Proceso de listado.
    - Algoritmos de matemática discreta.
    - Aplicaciones: Uber, Google Maps, Didi Waze, etc.
4. **La Evolución de la Programación:**
    - Historia de Cobol y la simplificación actual.
5. **Lenguajes de Alto Nivel: ¿Qué son?**
6. **La Percepción sobre la Programación: ¿Qué tan difícil es?**
7. **Introducción a Python: ¿Qué es?**
8. **Historia de Python: Origen del Nombre, Popularidad y Fecha de Nacimiento**
9. **¿Cómo funciona?: Variables**
    - Son como cajas donde puedes almacenar información para usarla más tarde en tu programa.
10. **¿Cómo funciona?: Funciones**
    - Bloques de código que realizan una tarea específica y pueden ser reutilizadas en cualquier parte de un programa.
11. **¿Cómo funciona?: Librerías**
    - Conjuntos de funciones y herramientas predefinidas que puedes usar para realizar tareas específicas sin tener que escribir todo desde cero.
12. **Aplicaciones de Python en la Actualidad: ¿Dónde se Usa?**
13. **Actividad: ¿cuánto necesito para pasar?**
    - Mini programa que usa variables y funciones para repasar lo que ya se explicó.
   

### Material de Soporte:
- [Video Introductorio sobre Inteligencia Artificial](https://youtu.be/RtevrQZCdAU?si=wKaAsK5Q-UobOIy-)
- `def calcular_nota_necesaria(notas, porcentajes, nota_minima):

    # Covertir porcentajes a fracciones
    porcentajes = [porcentaje / 100 for porcentaje in porcentajes]

    # Calcular la suma de las notas ponderadas
    suma_notas = 0
    for i in range(len(notas)):
        suma_notas += notas[i] * porcentajes[i] 

    # Calcular el porcentaje restante para la próxima nota	
    porcentaje_restante = 1 - sum(porcentajes)

    # Calcular la nota necesaria para pasar
    nota_necesaria = (nota_minima - suma_notas) / porcentaje_restante
    return nota_necesaria

# Ejemplo de uso:
notas = [3.0, 4.0, 3.5] # Notas obtenidas
porcentajes = [30, 30, 20] # Porcentajes de cada nota
nota_minima = 3.0 # Nota mínima para pasar

nota_necesaria = calcular_nota_necesaria(notas, porcentajes, nota_minima)
print(f'Necesitas sacar {nota_necesaria:.2f} en la próxima nota para pasar la materia.')
` `ddd`

