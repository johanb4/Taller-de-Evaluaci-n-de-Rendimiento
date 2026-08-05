# Taller de Evaluación de Rendimiento

Proyecto académico de **Sistemas Operativos** orientado al análisis del rendimiento de algoritmos paralelos para la multiplicación de matrices cuadradas.

El proyecto implementa y compara cuatro versiones del algoritmo de multiplicación de matrices utilizando **hilos POSIX (`pthread`)** y **procesos creados con `fork()`**, tanto con acceso clásico por columnas como mediante la transposición de la segunda matriz para mejorar la localidad de memoria.

## Objetivos

* Implementar multiplicación de matrices utilizando paralelismo con hilos y procesos.
* Comparar diferentes estrategias de acceso a memoria.
* Medir el tiempo de ejecución para distintos tamaños de matriz y niveles de paralelismo.
* Automatizar múltiples ejecuciones para obtener datos para el análisis estadístico.
* Evaluar métricas como tiempo promedio, aceleración y eficiencia.

## Implementaciones

| Programa      | Paralelismo           | Estrategia                              |
| ------------- | --------------------- | --------------------------------------- |
| `mxmPosixFxC` | Hilos POSIX           | Multiplicación clásica                  |
| `mxmPosixFxT` | Hilos POSIX           | Multiplicación con matriz B transpuesta |
| `mxmForkFxC`  | Procesos con `fork()` | Multiplicación clásica                  |
| `mxmForkFxT`  | Procesos con `fork()` | Multiplicación con matriz B transpuesta |

La versión transpuesta convierte las columnas de la segunda matriz en filas contiguas, buscando mejorar el aprovechamiento de la memoria caché durante la multiplicación.

## Tecnologías utilizadas

* Lenguaje C
* POSIX Threads (`pthread`)
* Procesos con `fork()`
* Perl
* GNU Make
* GCC
* Linux
* Medición de tiempo con `gettimeofday()`

## Estructura del proyecto

```text
Taller-de-Evaluacion-de-Rendimiento/
├── bin/                 # Ejecutables generados
├── Soluciones/          # Archivos .dat con resultados
├── src/
│   ├── moduloMM.c       # Funciones compartidas
│   ├── moduloMM.h       # Declaraciones del módulo
│   ├── mxmPosixFxC.c    # Versión clásica con pthreads
│   ├── mxmPosixFxT.c    # Versión transpuesta con pthreads
│   ├── mxmForkFxC.c     # Versión clásica con fork
│   └── mxmForkFxT.c     # Versión transpuesta con fork
├── lanzador.pl          # Automatización de ejecuciones
└── Makefile             # Compilación del proyecto
```

## Requisitos

Se necesita un sistema Linux o compatible con POSIX y las siguientes herramientas:

```bash
sudo apt update
sudo apt install build-essential perl
```

## Compilación

Desde la carpeta principal:

```bash
make All
```

Esto genera los cuatro ejecutables dentro de `bin/`.

Para eliminar los ejecutables:

```bash
make clean
```

## Ejecución manual

Cada programa recibe el tamaño de la matriz y la cantidad de hilos o procesos:

```bash
./bin/nombrePrograma tamanoMatriz numeroHilosOProcesos
```

Ejemplo con una matriz de `800 × 800` y cuatro hilos:

```bash
./bin/mxmPosixFxC 800 4
```

Versión con matriz transpuesta:

```bash
./bin/mxmPosixFxT 800 4
```

Versión con procesos:

```bash
./bin/mxmForkFxC 800 4
```

La salida principal corresponde al tiempo de ejecución medido en microsegundos.

## Ejecución automatizada

El archivo `lanzador.pl` ejecuta las cuatro implementaciones utilizando:

* Tamaños de matriz: `200`, `800`, `1600` y `3200`.
* Cantidades de hilos o procesos: `1`, `2` y `4`.
* Repeticiones por configuración: `30`.

Para ejecutarlo:

```bash
chmod +x lanzador.pl
./lanzador.pl
```

También puede ejecutarse con:

```bash
perl lanzador.pl
```

Los resultados se guardan en `Soluciones/` con nombres como:

```text
mxmPosixFxC-800-Hilos-4.dat
mxmPosixFxT-1600-Hilos-2.dat
mxmForkFxC-3200-Hilos-1.dat
```

## Métricas de rendimiento

### Tiempo promedio

```text
Tpromedio = suma de los tiempos / número de ejecuciones
```

### Aceleración

```text
Speedup = T1 / Tp
```

Donde `T1` es el tiempo usando una unidad de ejecución y `Tp` es el tiempo usando `p` hilos o procesos.

### Eficiencia

```text
Eficiencia = Speedup / p
```

Estas métricas permiten analizar cuánto mejora el programa al aumentar el paralelismo y qué tan eficientemente aprovecha los recursos disponibles.

## Funcionamiento general

1. Se reserva memoria dinámica para las matrices.
2. Las matrices de entrada se inicializan con valores aleatorios.
3. El trabajo se divide por grupos de filas.
4. Cada hilo o proceso calcula una parte de la matriz resultante.
5. Se mide el tiempo total de ejecución.
6. El script de Perl repite las pruebas y guarda los resultados.

## Conocimientos aplicados

* Programación concurrente y paralela.
* Creación y sincronización de hilos POSIX.
* Creación y espera de procesos en Linux.
* Manejo dinámico de memoria.
* División de tareas.
* Localidad de memoria y uso de caché.
* Automatización de experimentos.
* Medición y análisis de rendimiento.

## Posibles mejoras

* Utilizar memoria compartida en las versiones con `fork()` para conservar los resultados calculados por los procesos hijos.
* Liberar dentro de cada hilo la memoria reservada para sus parámetros.
* Distribuir correctamente las filas restantes cuando el tamaño de la matriz no sea divisible entre el número de hilos.
* Validar los argumentos recibidos.
* Agregar una implementación secuencial como línea base.
* Generar automáticamente gráficas de tiempo, aceleración y eficiencia.
* Incluir una implementación con OpenMP.

## Autor

**Johan Manuel Barreto Ramírez**
Estudiante de Ingeniería de Sistemas
Pontificia Universidad Javeriana

## Contexto académico

Proyecto desarrollado para la asignatura de **Sistemas Operativos**, como práctica de evaluación de rendimiento, concurrencia y paralelismo aplicado a la multiplicación de matrices.
