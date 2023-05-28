# Inicio
El programa realizado, consiste en, mediante la toma de datos de la generación de energía eléctrica en España, poder realizar un análisis estadístico de los datos, mostrar datos deseados por el usuario, tomando todas estas opciones a través de un menu.
# Objetivos
Los objetivos principales eran crear un código capaz de poder leer el fichero con los datos de las energías renovables y con ello, poder después, realizar los distintos cálculos estadísticos, además de mostrar valores por pantalla o guardar datos. Todo ello además tenía que ser realizado con un código en el que se utilizasen ficheros para leer y escribir, también vectores estructuras y además debía de contener un menú para poder decidir que acciones realizar.
# ¿Cómo funciona el programa?
El programa se inicia con un menu de 3 opciones:
//menu principal imagen.
- **salir**: se finaliza el programa
- **Cargar fichero de datos**:donde se comprueba el fichero, se lee y se guardan los datos en vectores, para después poder realizar los distintos cálculos y operaciones que el usuario desee.
- **Información sobre el programa**:donde se te da información, a partir de un menú secundario, sobre cuales son las funcionalidades del programa(información sobre diversos cálculos, sobre ordenar datos y sobre guardar datos).

En el caso de haber seleccionado **Cargar fichero de datos**, y despues de leer y guardar los datos, se lleva a un segundo menu en el que te dan las opciones de:
// imagen menu final
- **Diversos cálculos**: donde se te dan las opciones a partir de los datos del fichero de calcular el mínimo el máximo, el mínimo, la media mensual en los 2 años y la media anual.
- **Cargar resultados**: se muestran los valores para cada tipo de generación de energía eléctrica.
- **Busqueda de reultados**: mediante la introducción de un mes y un año, se muestran los datos específicos que desea el usuario.
- **salir**: vuelves al menu inicial.

# Funciones
Entre las funciones que se utilizan en este programa, se encuentran:

1. Función `void menu_principal(int *opcion)` que lo que hace es desde u principio, imprimir todas las posibilidades que te da el **menu principal**, para poder elegir que se desea hacer.

2. La función `void informacion(int *info)`, esta colocada después del menu, ya que es una de las opciones a tomar, esta función te muestra información sobre las distintas opciones que tiene el programa.

3. Función `void menu_secundario(int *seleccion, datos valores[])`, se utiliza para poder seleccionar entre los ditintos cálculos estádisticos y de muestra de datos a partir del fichero "generacion_por_tecnologias_21_22.csv". Esta función se basa en un **switch-case**, para poder elegir entre las distintas opciones.

4. Función `int apertura_lectura_guardardatos(datos valores[], int n)`, nos ayuda a poder leer el fichero, en el origen en modo lectura, y en destino en modo escritura, carácter por carácter hasta llegar al EOF y asi poder modificar las comas, por puntos y de esa manera luego poder utilizarlo.

5. Función `void diversos_calculos(datos valores[], int n)`, con los datos del fichero y mediante bucles for, nos permite calcular las distintas variables que necesitamos, por ejemplo para el caso de hidraulica(es el mismo proceso en el resto de casos):
double sumatorio_hidraulica = 0, max_hidraulica= valores[0].Hidraulica, min_hidraulica= valores[0].Hidraulica;
```
    for(i = 0; i < n; i++)
    {
        sumatorio_hidraulica += valores[i].Hidraulica;
    }

    for(i = 0; i < n; i++)
    {
        if(max_hidraulica < valores[i].Hidraulica)
        {
            max_hidraulica = valores[i].Hidraulica;
        }
    }

    for(i = 0; i < n; i++)
    {
        if(min_hidraulica > valores[i].Hidraulica)
        {
            min_hidraulica = valores[i].Hidraulica;
        }
    }
```
Después de realizar los cálculos, te imprime los resultados para la variable elegida.

6.Otra de las opcones que te daba el menu era cargar resultados, eso lo hacemos mediante la función `void cargar_resultados(datos valores[], int n)` mediante la utilizacion de bucles for, se muestran todos los resultados.

7. la función `void busqueda_resultados(datos valores[], int n)`, nos ayuda a buscar un dato dependiendo del mes y del año introducido por el usuario, dandonos la opcion de conocer los datos de una variable en el periódo de tiempo introduciodo.

# Ficheros
En este programa, se ha hecho uso del fichero "generacion_por_tecnologias_21_22.csv",(Comma Separated Value) en el cual venian los datos de los ditintas variables, un total de 17 fuentes de energía ademas de fechas por meses de los años 2021 y 2022.

 
