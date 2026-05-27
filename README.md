# Tarea 1 — Simulación del Juego de la Vida de Conway
Computacion Paralela y Distribuida
**Estudiante:** Melany Sofía Ramírez Anchia

## Requisitos del sistema

- Python 3.9 o una versión superior.
- Las dependencias especificadas en el archivo `requirements.txt`.

## Instalación del entorno

Ejecute el siguiente comando para instalar las librerías necesarias:

```bash
python -m pip install -r requirements.txt
```

## Ejecución del programa

### Visualización animada de patrones clásicos

Para ejecutar una simulación animada del Juego de la Vida con un patrón específico:

```bash
python main.py demo --pattern *tipo de patron* --size *tamaño del encuadre* --steps *numero de pasos*
```

Patrones incluidos en la implementación:

`block`, `beehive`, `blinker`, `toad`, `beacon`, `pulsar`, `glider`, `lwss`, `random`.

### Exportar la animación en formato GIF

Si desea guardar la simulación como archivo GIF:

```bash
python main.py demo --pattern pulsar --size 32 --steps 60 --save salida.gif --no-show
```

### Medición de rendimiento (Benchmark)

Para ejecutar pruebas de desempeño en distintos tamaños de grilla:

```bash
python main.py benchmark --sizes 32 64 128 256 512 1024 --iters 50
```

Como salida, el sistema genera distintas gráficas de análisis del rendimiento en la carpeta `resultados/`.

## Resultados obtenidos

### Ejemplo de simulación

![Animacion](evolucion.gif)

### Evaluación del rendimiento

**Escala lineal:** comparación entre el tiempo por iteración y el número de celdas, junto con referencias teóricas de complejidad **O(n)**, **O(n log n)** y **O(n²)**.

![Tiempo (escala lineal)](resultados/benchmark_lineal.png)

**Escala log-log:** permite observar la pendiente empírica del comportamiento temporal y estimar la complejidad real del algoritmo.

![Tiempo (escala log-log)](resultados/benchmark_loglog.png)

### Tabla de mediciones experimentales

Los siguientes tiempos fueron medidos con `--iters 20 --warmup 3` en esta máquina. Los valores pueden variar según el hardware.

| Grilla    | Celdas    | Paralelo (ms/iter) |
|------------|------------|-------------------|
| 32×32     | 1 024     | 0.0521 |
| 64×64     | 4 096     | 0.0607 |
| 128×128   | 16 384    | 0.0639 |
| 256×256   | 65 536    | 0.0645 |
| 512×512   | 262 144   | 0.1688 |
| 1024×1024 | 1 048 576 | 1.1081 |

## Discusión de resultados y conclusiones

### Complejidad observada experimentalmente

A partir del ajuste realizado mediante mínimos cuadrados sobre los valores logarítmicos, se obtiene una pendiente aproximada de **0.38**, notablemente por debajo del valor ideal de **1.0** para O(n).

Este resultado se explica por el efecto combinado de dos factores: el paralelismo de Numba (`prange`) amortigua el crecimiento del tiempo al distribuir el trabajo entre varios hilos, y el costo fijo de JIT domina en grillas pequeñas, comprimiendo artificialmente la pendiente inicial.

Teóricamente el algoritmo es **O(n)** — cada celda se procesa exactamente una vez por iteración — pero en la práctica la aceleración paralela hace que el tiempo escale de forma sub-lineal dentro del rango de tamaños medido.

En la representación log-log puede observarse que los datos experimentales se ubican por debajo de la curva de **O(n)**, alejándose significativamente de comportamientos más costosos como **O(n log n)** u **O(n²)**.

### Escalabilidad del uso de memoria

El consumo de memoria del simulador también presenta un comportamiento **lineal O(n)**.

Cada celda se almacena utilizando el tipo `np.uint8`, equivalente a **1 byte**, y el programa emplea dos buffers para implementar el mecanismo de *double buffering*. Por esta razón, el consumo total puede aproximarse como:

`2 * filas * columnas bytes`

| Grilla     | Memoria (2 buffers) |
|-------------|----------------------|
| 128x128    | 32 KB |
| 512x512    | 512 KB |
| 1024x1024  | 2 MB |
| 4096x4096  | 32 MB |

Esto permite ejecutar simulaciones relativamente grandes sin dificultades en equipos de escritorio convencionales.

### Limitaciones y cuellos de botella identificados

1. **Compilación inicial mediante JIT.**  
   La primera ejecución del kernel en Numba requiere un tiempo adicional de compilación cercano a **1–2 segundos**. Para evitar distorsiones, el benchmark incorpora una etapa de *warmup*.

2. **Limitación por ancho de banda de memoria.**  
   El algoritmo requiere múltiples lecturas por celda (la celda actual y sus ocho vecinas), mientras que las operaciones matemáticas son relativamente pocas. Debido a ello, el programa se comporta como un sistema *memory-bound*, lo que explica que el speedup paralelo se estabilice alrededor de **1.8x**, en lugar de crecer proporcionalmente al número de hilos disponibles.

3. **Sobrecarga de Python en grillas pequeñas.**  
   En tamaños reducidos, el costo de interacción entre Python y Numba representa una parte significativa del tiempo de ejecución.

### Conclusiones finales

- La implementación desarrollada presenta una complejidad teórica **O(n)** por iteración, con un comportamiento empírico **sub-lineal** (~n^0.38) gracias al paralelismo de Numba.
- El consumo de memoria es estrictamente **O(n)**: dos buffers uint8 de `filas × columnas` bytes cada uno.
- El principal cuello de botella en grillas grandes es el **ancho de banda de memoria** (cada celda requiere leer 9 valores), lo que limita el speedup paralelo.
- Para simulaciones de **8192×8192 o superiores** podrían explorarse **bit-packing**, aceleración con **Numba CUDA** o paralelización distribuida con **MPI**.
