# Procesamiento de Imágenes

## Funciones
### gray_img 
* Función: 
  * Convierte a escala de grises y aplica espejo horizontal. 
* Parametros: 
  * char mask[10]: Nombre base del archivo de salida.
  * char path[80]: Ruta del archivo BMP original. 
  * int *leidas: Puntero a entero para contar los bytes leídos. 
  * int *escritas: Puntero a entero para contar los bytes escritos. 
* Devuelve:  
  * Actualiza *leidas y *escritas, y genera la imagen en escala de grises. 
### invH_gray_img: 
* Función: 
  * Convierte a escala de grises y aplica espejo horizontal. 
* Parametros: 
  * char mask[10]: Nombre base del archivo de salida. 
  * char path[80]: Ruta del archivo BMP original. 
  * int *leidas: Puntero a entero para contar los bytes leídos. 
  * int *escritas: Puntero a entero para contar los bytes escritos 
* Devuelve: 
  * Actualiza *leidas y *escritas, y genera la imagen en escala de grises invertida horizontalmente
### invV_gray_img: 
* Función: 
  * Convierte a escala de grises y aplica espejo vertical. 
* Parametros: 
  * char mask[10]: Nombre base del archivo de salida. 
  * char path[80]: Ruta del archivo BMP original. 
  * int *leidas: Puntero a entero para contar los bytes leídos. 
  * int *escritas: Puntero a entero para contar los bytes escritos 
* Devuelve: 
  * Actualiza *leidas y *escritas, y genera la imagen en escala de grises invertida verticalmente
### invH_color_img: 
* Función: 
  * Aplica espejo horizontal a imagen a color. 
* Parametros: 
  * char mask[10]: Nombre base del archivo de salida. 
  * char path[80]: Ruta del archivo BMP original. 
  * int *leidas: Puntero a entero para contar los bytes leídos. 
  * int *escritas: Puntero a entero para contar los bytes escritos 
* Devuelve: 
  ** Actualiza *leidas y *escritas, y genera la imagen invertida horizontalmente
### invV_color_img: 
* Función: 
  * Aplica espejo horizontal a imagen a color. 
* Parametros: 
  * char mask[10]: Nombre base del archivo de salida. 
  * char path[80]: Ruta del archivo BMP original. 
  * int *leidas: Puntero a entero para contar los bytes leídos. 
  * int *escritas: Puntero a entero para contar los bytes escritos 
* Devuelve: 
  * Actualiza *leidas y *escritas, y genera la imagen invertida verticalmente
### blur_img: 
* Función: 
  * Aplica efecto de desenfoque en dos pasadas (horizontal y vertical) 
* Parametros: 
  * char mask[10]: Nombre base del archivo de salida. 
  * char path[80]: Ruta de la imagen BMP original. 
  * int kernel: Tamaño del kernel de desenfoque (De 55 a 155) 
  * int *leidas: Puntero a entero para contar los bytes leídos. 
  * int *escritas: Puntero a entero para contar los bytes escritos 
* Devuelve: 
  * Actualiza *leidas y *escritas, y genera la imagen con el blur especificado

## Procesamientos Realizados
### Escala de Grises
Esta transformación convierte cada píxel de la imagen de color (RGB) a una escala de grises. El valor de intensidad se calcula utilizando la fórmula perceptual: 
```
pixel = 0.21 * r + 0.72 * g + 0.07 * b;
```
Esto se implementa en la función gray_img del archivo 
transformation_proc.h. El procedimiento 
consiste en leer cada píxel, aplicar la fórmula para convertirlo a una intensidad de gris, y luego escribirlo tres veces (para cada canal RGB) en la imagen de salida. 
### Espejo Horizontal y Vertical (Color)
Estas transformaciones invierten la imagen en uno de sus ejes. La versión a color 
conserva la información RGB: 

* En invH_color_img, se invierte el orden de los píxeles por fila (horizontalmente). 
```
for (i = 0; i < alto; i++) { 
        for (k = ancho; k > 0; k--) { 
            int index = (i * ancho) + k; 
            fputc(arr_in_b[index], outputImage); 
            fputc(arr_in_g[index], outputImage); 
            fputc(arr_in_r[index], outputImage); 
        } 
        for (int p = 0; p < padding; p++) { 
            fputc(0x00, outputImage); 
        } 
} 
```
* En invV_color_img, se invierte el orden de las filas (verticalmente). 
```
for (i = alto - 1; i > 0; i--) { 
        for (k = 0; k < ancho; k++) { 
            int index = (i * ancho) + k; 
            fputc(arr_in_b[index], outputImage); 
            fputc(arr_in_g[index], outputImage); 
            fputc(arr_in_r[index], outputImage); 
        } 
         
 
        for (int p = 0; p < padding; p++) { 
            fputc(0x00, outputImage); 
        } 
} 
```

Ambas funciones leen la imagen en memoria y luego reordenan los píxeles antes de escribir la imagen final. Esto requiere conocer la estructura de almacenamiento de los datos BMP y manejar correctamente el "padding" de bytes al final de cada fila. 
### Espejo Horizontal y Verical (Escala de Grises)
En estas funciones, primero se convierte la imagen a escala de grises, como en gray_img, y posteriormente se aplica el espejo, igual que en las versiones a color. Esto está implementado en invH_gray_img e invV_gray_img. A pesar de que el resultado visual parece sencillo, 
estas transformaciones requieren una manipulación precisa de arreglos de bytes y un conocimiento profundo del formato de archivo BMP. 
### Desenfoque (Blur)
El desenfoque consiste en suavizar la imagen al promediar los píxeles vecinos. En este caso, el usuario puede ingresar un tamaño de "kernel" entre 55 y 155. El valor introducido se usa para definir el radio del kernel con el que se aplica el efecto. El desenfoque se hace en dos pasadas: 

1. Promedio horizontal de los valores RGB de los píxeles vecinos. 
2. Promedio vertical de los resultados anteriores.

Esto reduce el ruido y produce un efecto visual de suavizado. El proceso está implementado en blur_img, que utiliza múltiples arreglos temporales para los tres canales de color (R, G, B) y recorre los píxeles vecinos para realizar el cálculo promedio. 
```
    int kernelRadius = (kernel - 1) / 2;

    for (int y = 0; y < alto; y++) {
        for (int x = 0; x < ancho; x++) {
            unsigned int bSum = 0, gSum = 0, rSum = 0;
            int count = 0;

            for (int kx = -kernelRadius; kx <= kernelRadius; kx++) {
                int nx = x + kx;
                if (nx >= 0 && nx < ancho) {
                    int index = y * ancho + nx;
                    bSum += arr_in_b[index];
                    gSum += arr_in_g[index];
                    rSum += arr_in_r[index];
                    count++;
                }
            }

            int index = y * ancho + x;
            arr_out_b[index] = bSum / count;
            arr_out_g[index] = gSum / count;
            arr_out_r[index] = rSum / count;
        }
    }

    for (int y = 0; y < alto; y++) {
        for (int x = 0; x < ancho; x++) {
            unsigned int bSum = 0, gSum = 0, rSum = 0;
            int count = 0;

            for (int ky = -kernelRadius; ky <= kernelRadius; ky++) {
                int ny = y + ky;
                if (ny >= 0 && ny < alto) {
                    int index = ny * ancho + x;
                    bSum += arr_out_b[index];
                    gSum += arr_out_g[index];
                    rSum += arr_out_r[index];
                    count++;
                }
            }

            int index = y * ancho + x;
            arr_out_b[index] = bSum / count;
            arr_out_g[index] = gSum / count;
            arr_out_r[index] = rSum / count;
        }
    }
```
# Paralelización
Dado que el procesamiento de 600 imágenes implica aplicar seis transformaciones distintas a cada una (un total de 3600 operaciones), se utilizó la biblioteca OpenMP para distribuir el trabajo en varios hilos (threads). Esto se hizo usando la siguiente directiva:
```
#pragma omp parallel for reduction(+:total_leidas, total_escritas)
```
Esta línea permite que el bucle que recorre las 100 imágenes sea ejecutado por varios hilos en paralelo, dividiendo las iteraciones de manera balanceada. Además, se usa reduction para acumular correctamente el total de bytes leídos y escritos, evitando condiciones de carrera. 
Se fijó un número de hilos mediante:
```
#define NUM_THREADS 13
omp_set_num_threads(NUM_THREADS); 
``` 
El tiempo total de ejecución se mide usando omp_get_wtime(), lo que permite obtener con precisión el rendimiento del procesamiento paralelo. 

# Interfaz

# Distribución

## Configuración de Equipos

## Modificaciones al Código

# Comparación de Costos