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
´´´
pixel = 0.21 * r + 0.72 * g + 0.07 * b;
´´´
Esto se implementa en la función gray_img del archivo 
transformation_proc.h (Revisar apendice en página 12). El procedimiento 
consiste en leer cada píxel, aplicar la fórmula para convertirlo a una intensidad de gris, y luego escribirlo tres veces (para cada canal RGB) en la imagen de salida. 
### Espejo Horizontal y Vertical (Color)
### Espejo Horizontal y Verical (Escala de Grises)
### Desenfoque

# Paralelización

# Interfaz

# Distribución

## Configuración de Equipos

## Modificaciones al Código

# Comparación de Costos