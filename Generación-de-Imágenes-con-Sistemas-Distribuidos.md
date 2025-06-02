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
transformation_proc.h (Revisar apendice en página 12). El procedimiento 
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
Ambas funciones leen la imagen en memoria y luego reordenan los píxeles antes de escribir la imagen final. Esto requiere conocer la estructura de almacenamiento de los datos BMP y manejar correctamente el "padding" de bytes al final de cada fila. 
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
### Espejo Horizontal y Verical (Escala de Grises)
### Desenfoque

# Paralelización

# Interfaz

# Distribución

## Configuración de Equipos

## Modificaciones al Código

# Comparación de Costos