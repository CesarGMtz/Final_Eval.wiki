# Procesamiento de Imágenes
Este proyecto consiste en implementar un sistema distribuido local con tres equipos conectados en red, capaz de procesar 600 imágenes de gran formato aplicando diversas transformaciones con técnicas de paralelización (OpenMP). Además, se comparan el rendimiento y el costo anual del sistema frente a una solución en la nube (AWS). El proyecto incluye una interfaz gráfica que permite seleccionar las imágenes, visualizar resultados y mostrar métricas clave del procesamiento.

## Funciones

### gray_img 
* Función: 
  * Convierte a escala de grises y aplica espejo horizontal. 

* Parámetros: 
  * char mask[10]: Nombre base del archivo de salida.
  * char path[80]: Ruta del archivo BMP original. 
  * const char *output_dir: Ruta del folder de salida.
  * int *leidas: Puntero a entero para contar los bytes leídos. 
  * int *escritas: Puntero a entero para contar los bytes escritos. 

* Devuelve:  
  * Actualiza *leidas y *escritas, y genera la imagen en escala de grises. 

### invH_gray_img: 
* Función: 
  * Convierte a escala de grises y aplica espejo horizontal. 

* Parámetros: 
  * char mask[10]: Nombre base del archivo de salida. 
  * char path[80]: Ruta del archivo BMP original. 
  * const char *output_dir: Ruta del folder de salida.
  * int *leidas: Puntero a entero para contar los bytes leídos. 
  * int *escritas: Puntero a entero para contar los bytes escritos.

* Devuelve: 
  * Actualiza *leidas y *escritas, y genera la imagen en escala de grises invertida horizontalmente.

### invV_gray_img: 
* Función: 
  * Convierte a escala de grises y aplica espejo vertical. 

* Parámetros: 
  * char mask[10]: Nombre base del archivo de salida. 
  * char path[80]: Ruta del archivo BMP original. 
  * const char *output_dir: Ruta del folder de salida.
  * int *leidas: Puntero a entero para contar los bytes leídos. 
  * int *escritas: Puntero a entero para contar los bytes escritos.

* Devuelve: 
  * Actualiza *leidas y *escritas, y genera la imagen en escala de grises invertida verticalmente.

### invH_color_img: 
* Función: 
  * Aplica espejo horizontal a imagen a color. 

* Parámetros: 
  * char mask[10]: Nombre base del archivo de salida. 
  * char path[80]: Ruta del archivo BMP original. 
  * const char *output_dir: Ruta del folder de salida.
  * int *leidas: Puntero a entero para contar los bytes leídos. 
  * int *escritas: Puntero a entero para contar los bytes escritos.

* Devuelve: 
  * Actualiza *leidas y *escritas, y genera la imagen invertida horizontalmente.

### invV_color_img: 
* Función: 
  * Aplica espejo horizontal a imagen a color. 

* Parámetros: 
  * char mask[10]: Nombre base del archivo de salida. 
  * char path[80]: Ruta del archivo BMP original. 
  * const char *output_dir: Ruta del folder de salida.
  * int *leidas: Puntero a entero para contar los bytes leídos. 
  * int *escritas: Puntero a entero para contar los bytes escritos.

* Devuelve: 
  * Actualiza *leidas y *escritas, y genera la imagen invertida verticalmente.

### blur_img: 
* Función: 
  * Aplica efecto de desenfoque en dos pasadas (horizontal y vertical).

* Parámetros: 
  * char mask[10]: Nombre base del archivo de salida. 
  * char path[80]: Ruta de la imagen BMP original. 
  * int kernel: Tamaño del kernel de desenfoque (De 55 a 155).
  * const char *output_dir: Ruta del folder de salida.
  * int *leidas: Puntero a entero para contar los bytes leídos. 
  * int *escritas: Puntero a entero para contar los bytes escritos.

* Devuelve: 
  * Actualiza *leidas y *escritas, y genera la imagen con el blur especificado.

## Procesamientos Realizados

### Escala de Grises
Esta transformación convierte cada píxel de la imagen de color (RGB) a una escala de grises. El valor de intensidad se calcula utilizando la fórmula perceptual: 

```
pixel = 0.21 * r + 0.72 * g + 0.07 * b;
```

Esto se implementa en la función gray_img del archivo transformation_proc.h. El procedimiento consiste en leer cada píxel, aplicar la fórmula para convertirlo a una intensidad de gris, y luego escribirlo tres veces (para cada canal RGB) en la imagen de salida. 

### Espejo Horizontal y Vertical (Color)
Estas transformaciones invierten la imagen en uno de sus ejes. La versión a color conserva la información RGB: 

* En invH_color_img, se invierte el orden de los píxeles por fila (horizontalmente). 

```
for (int i = 0; i < alto; i++) {
        unsigned char *src_row_start = arr_in + (i * row_size_padded);
        unsigned char *dest_row_start = arr_out + (i * row_size_padded);
        for (int j = 0; j < ancho; j++) {
            b = src_row_start[j * 3 + 0];
            g = src_row_start[j * 3 + 1];
            r = src_row_start[j * 3 + 2];

            dest_row_start[(ancho - 1 - j) * 3 + 0] = b;
            dest_row_start[(ancho - 1 - j) * 3 + 1] = g;
            dest_row_start[(ancho - 1 - j) * 3 + 2] = r;
        }
        for (int p = 0; p < padding; p++) {
            dest_row_start[(ancho * 3) + p] = src_row_start[(ancho * 3) + p];
        }
}
```

* En invV_color_img, se invierte el orden de las filas (verticalmente). 

```
for (int i = 0; i < alto; i++) {
        unsigned char *src_row_start = arr_in + ((alto - 1 - i) * row_size_padded);
        unsigned char *dest_row_start = arr_out + (i * row_size_padded);
        memcpy(dest_row_start, src_row_start, row_size_padded);
} 
```

Ambas funciones leen la imagen en memoria y luego reordenan los píxeles antes de escribir la imagen final. Esto requiere conocer la estructura de almacenamiento de los datos BMP y manejar correctamente el "padding" de bytes al final de cada fila. 

### Espejo Horizontal y Verical (Escala de Grises)
En estas funciones, primero se convierte la imagen a escala de grises, como en gray_img, y posteriormente se aplica el espejo, igual que en las versiones a color. Esto está implementado en invH_gray_img e invV_gray_img. A pesar de que el resultado visual parece sencillo, estas transformaciones requieren una manipulación precisa de arreglos de bytes y un conocimiento profundo del formato de archivo BMP. 

### Desenfoque (Blur)
El desenfoque consiste en suavizar la imagen al promediar los píxeles vecinos. En este caso, el usuario puede ingresar un tamaño de "kernel" entre 55 y 155. El valor introducido se usa para definir el radio del kernel con el que se aplica el efecto. El desenfoque se hace en dos pasadas: 

1. Promedio horizontal de los valores RGB de los píxeles vecinos. 
2. Promedio vertical de los resultados anteriores.

Esto reduce el ruido y produce un efecto visual de suavizado. El proceso está implementado en blur_img, que utiliza múltiples arreglos temporales para los tres canales de color (R, G, B) y recorre los píxeles vecinos para realizar el cálculo promedio. 

```
    int kernelRadius = (kernel - 1) / 2;

    for (int y = 0; y < alto; y++) {
        for (int x = 0; x < ancho; x++) {
            long bSum = 0, gSum = 0, rSum = 0;
            int count = 0;

            for (int kx = -kernelRadius; kx <= kernelRadius; kx++) {
                int nx = x + kx;
                if (nx >= 0 && nx < ancho) {
                    int index =( y * ancho + nx) * 3;
                    bSum += arr_in[index + 0];
                    gSum += arr_in[index + 1];
                    rSum += arr_in[index + 2];
                    count++;
                }
            }

            int index = (y * ancho + x) * 3;
            arr_temp[index + 0] = (unsigned char)(bSum / count);
            arr_temp[index + 1] = (unsigned char)(gSum / count);
            arr_temp[index + 2] = (unsigned char)(rSum / count);
        }
    }

    for (int y = 0; y < alto; y++) {
        for (int x = 0; x < ancho; x++) {
            long bSum = 0, gSum = 0, rSum = 0;
            int count = 0;

            for (int ky = -kernelRadius; ky <= kernelRadius; ky++) {
                int ny = y + ky;
                if (ny >= 0 && ny < alto) {
                    int index = (ny * ancho + x) * 3;
                    bSum += arr_temp[index + 0];
                    gSum += arr_temp[index + 1];
                    rSum += arr_temp[index + 2];
                    count++;
                }
            }

            int index = (y * ancho + x) * 3;
            arr_out[index + 0] = (unsigned char)(bSum / count);
            arr_out[index + 1] = (unsigned char)(gSum / count);
            arr_out[index + 2] = (unsigned char)(rSum / count);
        }
    }
```
# Paralelización
Dado que el procesamiento de 600 imágenes implica aplicar seis transformaciones distintas a cada una (un total de 3600 operaciones), se utilizó la biblioteca OpenMP para distribuir el trabajo en varios hilos (threads). Esto se hizo usando la siguiente directiva:

```
#pragma omp parallel for reduction(+:total_leidas, total_escritas)
```

Esta línea permite que el bucle que recorre las 600 imágenes sea ejecutado por varios hilos en paralelo, dividiendo las iteraciones de manera balanceada. Además, se usa reduction para acumular correctamente el total de bytes leídos y escritos, evitando condiciones de carrera. 
Se fijó un número de hilos mediante:

```
#define NUM_THREADS 13
omp_set_num_threads(NUM_THREADS); 
``` 

El tiempo total de ejecución se mide usando omp_get_wtime(), lo que permite obtener con precisión el rendimiento del procesamiento paralelo. 

# Interfaz
<img src="https://github.com/user-attachments/assets/f844a25b-0e99-437c-ade5-bd2d0eb02744" alt="image" width="300">

La interfaz gráfica del sistema fue desarrollada utilizando PyQt5, con el objetivo de facilitar la interacción del usuario con el sistema distribuido de procesamiento de imágenes. Esta interfaz permite gestionar de manera intuitiva la entrada, el procesamiento y el monitoreo del progreso de las imágenes, así como mostrar información relevante sobre el rendimiento del sistema.

## Características principales
1. Selección de carpeta de entrada
<img src="https://github.com/user-attachments/assets/cf151ed1-5b49-4790-843a-7dfa1cfe6efd" alt="image" width="300">

La interfaz permite al usuario seleccionar la carpeta que contiene las imágenes a procesar. Esta acción activa automáticamente un conteo de los archivos BMP con nombre img_<número>.bmp, preparando al sistema para su procesamiento.

2. Visualización de carpeta de salida
<img src="https://github.com/user-attachments/assets/fa488ae2-898c-4ad4-921d-7c9c0ca7c181" alt="image" width="300">

Una vez iniciado el procesamiento, la interfaz indica la ruta de la carpeta donde se almacenarán las imágenes procesadas, facilitando su localización posterior.

3. Selector de kernel para desenfoque
<img src="https://github.com/user-attachments/assets/4f33fefb-8544-42cf-9b54-9fe8283f6f8d" alt="image" width="300">

Se incluye un slider que permite ajustar el valor del kernel utilizado en el efecto de desenfoque. El usuario puede seleccionar un valor entre 55 y 155, como fue requerido en el reto.

4. Progreso estimado
<img src="https://github.com/user-attachments/assets/9cdacc11-1b8c-4136-b20f-3184cc50ca82" alt="image" width="300">

Se presenta una barra de progreso que estima visualmente el avance del procesamiento con base en los registros que genera el archivo arc1.txt, actualizado por el backend del sistema.

5. Área de mensajes y métricas
<img src="https://github.com/user-attachments/assets/8a1e01d2-66d1-4abb-bba4-116dabec70c6" alt="image" width="300">

La interfaz cuenta con un campo de texto de solo lectura que muestra:
  * La cantidad total de imágenes detectadas.
  * El nombre del archivo actualmente procesado.
  * Mensajes de estado y errores del procesamiento.
  * Métricas al finalizar el procesamiento:
  * Localidades leídas y escritas.
  * Tasa de procesamiento (MB/segundo).
  * Comparativa de costos entre equipos locales y AWS.

6. Botones de control
  * Iniciar procesamiento: ejecuta el programa en C encargado del procesamiento distribuido.
  * Reiniciar sistema: detiene cualquier procesamiento activo, limpia el entorno e inicializa nuevamente la interfaz.

7. Submenú de equipo

El menú "Equipo" contiene los nombres y matrículas de los miembros responsables del desarrollo de la interfaz gráfica:

<img src="https://github.com/user-attachments/assets/b93cbc29-4998-47de-89d1-1b57b7812bd0" alt="image" width="300">

## Arquitectura técnica
La interfaz está compuesta por tres clases principales:
* MainWindow: contiene la lógica de interacción del usuario y controla el ciclo de procesamiento.
* ProcessorThread: ejecuta el binario en C responsable del procesamiento, capturando errores en tiempo de ejecución.
* ProgressMonitorThread: realiza el seguimiento de la carpeta de salida para actualizar la barra de progreso y mostrar información del proceso en curso.

# Distribución

## Configuración de Equipos

### VMs
| ub0 (Master) | ub1 (Esclavo) | ub2 (Esclavo) |
|--------------|---------------|---------------|
| <img width="233" alt="image" src="https://github.com/user-attachments/assets/50362b26-89be-487a-bf4e-1d5d4ffd6e8f" /> | <img width="233" alt="image" src="https://github.com/user-attachments/assets/495bfb63-bbe7-430d-8ea0-d3af3fff0c8b" /> | <img width="233" alt="image" src="https://github.com/user-attachments/assets/24b7c98c-34fc-4975-b6f6-eca7928d51c2" /> |



En este caso, lo más interesante sobre la configuración que le dimos a las VMs es la parte del Network Adapter, en el cual tuvimos que habilitar 2, uno en NAT para el acceso a internet, y, otro, en bridge, para la conexión local por medio del switch.

### Cluster
Para lograr la conexión entre los equipos, lo primero que se hizo fue definir un segmento de red sobre el cual trabajar y, con ello, se asignaron IPs a cada equipo:

```
RED: 192.168.20.0 /24

UB0: 192.168.20.1
UB1: 192.168.20.2
UB2: 192.168.20.3
```

Una vez habiendo asignado las direcciones IP, cada equipo tuvo que configurar su archivo 00-installer-config.yaml, para esto se ejecutó `sudo nano /etc/netplan/00-installer-config.yaml` y se agregó lo siguiente:

```
network:
  version: 2
  ethernets:
    ens33: # Depende el protocolo del equipo
    addresses: [192.168.20.1/24] # IP del equipo
    dhcp4: no
```

Una vez guardado el archivo, se aplica la configuración ejecutando `sudo netplan apply`, esto se puede confirmar ejecutando `ip a`, revisando que aparezca la IP definida:

<img width="233" alt="image" src="https://github.com/user-attachments/assets/bffc595d-73e9-4f5a-9f35-fbbe305244c3" />

Luego, para facilitar las referencias a los demás equipos, se edita el archivo hosts ejecutando `sudo nano /etc/hosts`, agregando, en este caso:

```
192.168.20.1 ub0
192.168.20.2 ub1
192.168.20.3 ub2
```

## Modificaciones al Código

# Comparación Local vs Sistema Distribuido
| Sistema             | Caracteísticas                                                                                                      |
|---------------------|---------------------------------------------------------------------------------------------------------------------|
| Dell Precision      | <img src="https://github.com/user-attachments/assets/402b8225-4ee0-4be0-969c-13690ae1523a" alt="image" width="300"> |
| Asus TUF            | <img src="https://github.com/user-attachments/assets/28cb68fd-d5d0-4d25-b826-105d17f26c3f" alt="image" width="300"> |
| Asus ZenBook        | <img src="https://github.com/user-attachments/assets/28f00a44-0fb8-4cf8-88c3-62649b590c2d" alt="image" width="300"> |
| Sistema Distribuido | <img src="https://github.com/user-attachments/assets/a0d3c82c-9de9-4710-af8e-571ca08c5b16" alt="image" width="300"> |

# Comparación de Equipos
|         | Lenovo              | Lanix               | PC Gaming   |
|---------|---------------------|---------------------|-------------|
| CPU     | Intel Core i7-14700 | Intel Core i3-1215U | AMD Ryzen 5 |
| RAM     | 16GB                | 16GB                | 32GB        |
| SO      | Linux               | Linux               | Linux       |
| Nucleos | 20                  | 6                   | 6           |
| Consumo | 300W                | 55W                 | 600W        |

# Comparación de Precios (Mensual)
| Precio | Lenovo  | Lanix  | PC Gaming |
|--------|---------|--------|-----------|
| Local  | $9.36   | $1.72  | $18.72    |
| AWS    | $368.64 | $39.94 | $326.4    |
