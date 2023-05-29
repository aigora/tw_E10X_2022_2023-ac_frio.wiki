# Inicio
El programa realizado, consiste en, mediante la toma de numerosos datos de un archivo proporcionado por la pagina web de Red Eléctrica Española sobre la generación de energía eléctrica en España, poder realizar una serie de operaciones y mostrar tales datos al usuario por pantalla, tomando todas estas opciones a través de un menú.

# Objetivos
Los objetivos principales son crear un código capaz de poder leer el fichero con los datos de las todas las diferentes energías producidas en España, guardarlos, y con ellos, poder después realizar los distintos cálculos estadísticos, mostrar valores por pantalla y buscar datos. Todo ello realizado con un código que permita la utilización de ficheros que contengan las diferentes funciones para leer, escribir, realizar los cálculos, etc. También con el uso de vectores de estructuras para facilitar la recopilación y uso de los datos y, además, contener menús para poder decidir que acciones realizar.

# ¿Cómo funciona el programa?
Esta dividido en tres archivos de código. La función principal la lleva a cabo la main (**base de datos.c**), debido a que es la unión de las funciones y órgano que hace que todo funcione correctamente. Además, se inicializan la principales variables, punteros y tipos de datos. La segunda es la **libreria de funciones.c**, donde reside el código de las funciones. Y la ultima es la **libreria de funciones.h**, donde se aloja las cabeceras de las funcones.
Una vez compilado y ejecutado el programa se inicia con el menú principal con 3 opciones:
![](https://github.com/aigora/tw_E10X_2022_2023-ac_frio/blob/master/imagenes%20para%20la%20wiki/menu%20principal.png)
- **salir**: se finaliza el programa.
- **Cargar fichero de datos**: se comprueba el archivo, se modifica, se lee y se guardan los datos en vectores de estructuras para después acceder al segundo menú y poder realizar las distintas operaciones que el usuario desee.
- **Información sobre el programa**: se da la información, a partir de un menú secundario, sobre cuales son y que hacen las funcionalidades del programa (información sobre las opciones diversos cálculos, búsqueda de datos y mostrar datos).

En el caso de haber seleccionado **Cargar fichero de datos**, el programa modifica el archivo, lee y guarda los datos, y te lleva a un segundo menú en el que te dan las opciones de:
![](https://github.com/aigora/tw_E10X_2022_2023-ac_frio/blob/master/imagenes%20para%20la%20wiki/menu%20secundario.png)
- **Diversos cálculos**: se da la opción de elegir sobre que tipo de energía quieres realizar los cálculos a partir de los datos extraídos y te muestra el total producido, la media anual y mensual producida, el máximo y el mínimo en los 2 años de datos recogidos.
- **Carga resultados**: se muestran por pantalla todos los valores para cada tipo de generación de energía eléctrica.
- **Búsqueda de datos**: mediante la introducción de un mes y un año, y luego la elección del tipo de energía, se muestra el dato específico que el usuario solicito.
- **salir**: se vuelve al menú inicial.

# Funciones
Las funciones que se utilizan en este programa son:

1. Función `void menu_principal(int *opcion)`, es la principal pantalla del programa, imprime todas las opciones que te da el **menu principal**, para poder elegir que se desea hacer. El argumento es un puntero de tipo entero que se utiliza de puente para seleccionar la opción en la función principal main.  

2. Función `void informacion(int *info)`, situada después de la función menú principal, esta función es una guía informativa sobre las distintas opciones que tiene el programa y que es lo que hacen. El argumento de la función es otro puntero de tipo entero que realiza de forma similar la conexión entre la función y el main. Emplea un **switch-case**, para poder elegir entre las distintas opciones. 

3. Función `void menu_secundario(int *seleccion, datos valores[])`, se utiliza para seleccionar entre las opciones de distintos cálculos, búsqueda de datos y carga de resultados. Emplea un **switch-case**, para poder elegir entre las distintas opciones. Los argumentos de la función son un puntero de tipo entero que tiene el mismo propósito que las dos funciones anteriores, elegir la opción; y el tipo de datos estructura que lleva almacenado todos y cada unos de los vectores con los datos numéricos recogidos de cada tipo de energía con los que realizar los cálculos.

4. Función `int apertura_lectura_guardardatos(datos valores[], int n)`, se encarga de modificar el archivo .csv para facilitar su lectura debido a que originalmente la lectura de este resulta complicada. Transforma los caracteres '/' y '"' para convertirlos en espacios, y las comas (,) en puntos (.). Estos cambios los guarda en un archivo que se crea automáticamente nuevo de tipo .txt desde el cual se realiza la lectura y guarda de datos. Pensado así para respetar el archivo original. Los argumentos son el tipo de datos estructura para guardar los datos y un tipo de dato entero para indicar la cantidad de datos. 

5. Función `void diversos_calculos(datos valores[], int n)`, con los datos del leídos y mediante bucles for, nos permite calcular las distintas variables que se necesitan, por ejemplo para el caso de hidraulica(es el mismo proceso en el resto de casos):
```
    double sumatorio_hidraulica = 0, max_hidraulica= valores[0].Hidraulica, min_hidraulica= valores[0].Hidraulica;
	int mesmax_hidraulica = 0, anomax_hidraulica = 0, mesmin_hidraulica = 0, anomin_hidraulica = 0;

    for(i = 0; i < n; i++)
    {
        sumatorio_hidraulica += valores[i].Hidraulica;
    }

    for(i = 0; i < n; i++)
    {
        if(max_hidraulica <= valores[i].Hidraulica)
        {
            max_hidraulica = valores[i].Hidraulica;
            mesmax_hidraulica = i+1;
        }
    }

    for(i = 0; i < n; i++)
    {
        if(min_hidraulica >= valores[i].Hidraulica)
        {
            min_hidraulica = valores[i].Hidraulica;
            mesmin_hidraulica = i+1;
        }
    }

	if(mesmax_hidraulica <=  12)
    {
    	anomax_hidraulica = 2021;
	}
	if((mesmax_hidraulica > 12) && (mesmax_hidraulica <= 24))
	{
		mesmax_hidraulica = mesmax_hidraulica - 12;
		anomax_hidraulica = 2022;
	}

	if(mesmin_hidraulica <=  12)
    {
    	anomin_hidraulica = 2021;
	}
	if((mesmin_hidraulica > 12) && (mesmin_hidraulica <= 24))
	{
		mesmin_hidraulica = mesmin_hidraulica - 12;
		anomin_hidraulica = 2022;
	}
```
Después de realizar los cálculos, solicita al usuario que elija sobre que tipo de energía mostrar los resultados. Los argumentos de la función son los mismo que la función anterior exceptuando en que la variable n es un numero menor debido a que no se requiere el dato correspondiente al nombre del tipo de energía, solo la cantidad de datos numéricos.

6. Función `void cargar_resultados(datos valores[], int n)`, mediante la utilización de bucles for, se muestran por pantalla todos los datos del archivo. Utiliza los mismos argumentos que la función anterior.

7. Función `void busqueda_resultados(datos valores[], int n)`, te permite buscar un dato en específico a través de una fecha introducida por el usuario, concretamente un mes y un año del periodo que ofrece el archivo, dándonos la opción de conocer los datos de una variable en el periodo de tiempo introducido. Utiliza los mismos argumentos que las funciones anteriores.

# Ficheros
En este programa, se ha hecho uso del fichero "generacion_por_tecnologias_21_22.csv" (Comma Separated Value), en el cual vienen los datos de las distintas variables, un total de 17 fuentes de energía además de fechas por meses de los años 2021 y 2022.

# Librerías
- `#include <stdio.h>`: Proporciona el núcleo de las capacidades de entrada/salida del lenguaje C  .
- `#include <string.h>`: Para manipulación de cadenas de caracteres.
- `#include <locale.h>`: Para que permite ubicar la hora e idioma de la región.
- `#include "libreria de funciones.h"`: Librera personal creada específicamente para la utilización de las funciones descritas debido a que aloja la cabeceras de estas.


# Funcionalidades implementadas
- `system("cls")`: Es un tipo de funcionalidad utilizada para borrar la pantalla.
- `setlocale (LC_CTYPE,"spanish")`: Para poder utilizar la letra ñ y poner acentos.
