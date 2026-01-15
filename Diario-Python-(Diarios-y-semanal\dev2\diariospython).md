# Diario

## Flujos de ejecución

### Archivo [generar_diario.py](generar_diario.py)

1. En el archivo [generar_diario.py](generar_diario.py) se ejecuta la función `main()`
   1. Se llama a la función `parse_config()` que lee el archivo [config.yaml](config.yaml), donde hay algunos parámetros útiles para detectar errores cuando se modifique el código.
   2. Se llama a la función `_get_diary_type_from_hour()` que basado en la hora de generación del diario devuelve el "opening" o el "closing"
   3. Se llama a la función `download_data()`. Esta función descargará los datos correspondientes al día de hoy a través de la API de Eikon/Refinitiv/Reuters (o como quiera que se llame). **Esta función solo funcionará si estamos ejecutando el script desde la máquina virtual**, ya que los ordenadores locales no tienen instalada la aplicación de escritorio de Eikon. Esta función llama a su vez al archivo [descargar_datos_eikon.py](descargar_datos_eikon.py) donde se realiza toda la descarga de datos (***ver sección siguiente***)
   4. Se crea el documento word donde se escribirán las tablas, los gráficos y el texto, llamado [template_diario.docx](template_diario.docx)
   5. Se llama a la función `styles()` que formatea la sección donde se encuentran el título y subtítulo del documento word
   6. Se llama a la función `fill()` que rellena el documento Word (utilizando python-docx) con un grupo estructurado de tablas, títulos, gráficos y parágrafos basado en las definiciones de los mismos hechos en los archivos pertienentes. Esta función llama a su vez a las siguientes funciones:
      * Función `bolsas_plots()` para generar un doble gráfico donde se muestre la evolución de los principales índices de EEUU y de Europa
      * Función `generate()` dentro del archivo [generar_tablas_word.py](generar_tablas_word.py) que, a su vez llamando a múltiples otras funciones, se ocupa de generar la estructura de las tablas (***ver sección correspondiente más abajo***)
      * Función `divisas_plots_doble()` que se ocupa de crear un doble gráfico, uno para las divisas y otro para el bitcoin y metales preciosos
      * Función `materias_primas_plots()` para generar un gráfico con la evolución temporal de las distintas materias primas.

   7. Se llama a la función `footer()` que a su vez llama a la función `_legend()` para añadir al documento Word (utilizando python-docx) los pies de página y la leyenda especificada.
   8. Se llama a la función `save()` que, partiendo del documento [template_diario.docx](template_diario.docx), formatean el documento final a partir de los datos descargados.

### Funcionamiento de la descarga de datos: añadir el dato diario a la serie vía Reuters mediante el archivo [descargar_datos.py](generation/descargar_datos.py)

1. El histórico de datos se almacena en la carpeta [historic](historic/). Esta contiene archivos con extensión [.feather](https://arrow.apache.org/docs/python/feather.html), en la práctica, lo mismo que archivos con extensión .csv, pero no aptos para la lectura humana, a cambio, ocupan menos espacio en disco y el ordenador es capaz de leerlos más rápido.
   * El archivo `historic_{fecha}.feather` contiene datos de cierre de mercado desde el 31/12/2007 hasta el día laborable inmediatamente anterior a `fecha`.
2. De la descarga de archivos se encarga la función `generate_diary_tables()`, que está en el archivo [descargar_datos_eikon.py](descargar_datos_eikon.py).
   1. Carga en memoria el archivo que contiene datos hasta el antepenúltimo día laborable (el archivo `historic_{hoy - 1}.feather` contiene los datos de cierre hasta "hoy-2" - anteayer - incluido).
   2. Se llama a la función `download_new_data()` dos veces para descargar: 
      
      2.1. Los datos correspondientes al cierre del último día laborable (que entendemos consolidados), los añade al histórico cargado en memoria (que era `historic_{hoy - 1}.feather` con datos de cierre hasta anteayer) y guarda el nuevo histórico en un archivo `historic_{hoy}.feather` (con datos de cierre de mercado hasta ayer incluido)

      2.2. Los datos del día corriente (los datos correspondientes a la tarde del día de hoy cuando se elabora el diario), los añade al histórico cargado en memoria (`historic_{hoy}.feather` con los datos de cierre de mercado hasta "hoy-1") y guarda el resultado en el archivo consolidado [flash.feather](historic/flash.feather), que contiene por tanto los datos de cierre de mercado hasta "hoy-1" (o sea, ayer) más el dato de la tarde que se produce el diario.

      2.3. Se llama a la función `_fix_new_data()` que realiza una limpieza e imputación de datos sobre un DataFrame ("new_data") rellenando valores faltantes o incompletos utilizando datos de conjuntos anteriores ("last_data", "yield_data")
   3. A partir de un dataframe ("updated_data") elabora dos tablas de forma dinámica llamando a la función `_generate_table()`: una tabla para desviaciones (datos parecido a lo que sería un z-score y que se calculan llamando a la función `_compute_deviations()`) y la tabla de valores principales. Los archivos se guardan en archivos .csv y .feather. Se llaman a los diccionarios que respectivamente se encuentran en los archivos [tables.py](tables.py) y [rics.py](rics.py) para ir generando las tablas a partir de esta información.

   4. Para añadir a la serie los nuevos datos descargados y los cálculos ("new_row") se llama a la función `add_row()` que se encuentra dentro del archivo [historical_deviation.py](historical_deviation.py). Además maneja datos faltantes, calcula valores derivados, calcula diferencias con respecto a datos anteriores y actualiza estadísticas móviles y acumuladas, para lo cual llama a distintas funciones dentro del archivo [historical_deviation.py](historical_deviation.py) (***ver sección siguiente***)

### Funcionamiento de la manipulación y cálculo de datos: archivo [historical_deviation.py](deviation/historical_deviation.py)

Este archivo se ocupa de los cálculos y manipulación de los datos, mediante los cuales se actualizan las tablas del diario Word. El archivo [historical_deviation.py](deviation/historical_deviation.py) es llamado por los siguientes dos archivos:

1. Archivo [reform.py](reform.py): script utilizado para añadir (1) añadir nuevas series al flash desde el inicio, y/o (2) añadir desde el inicio cálculos sobre series ya existentes. 

   Este script añade por tanto al flash series nuevas desde el inicio. Una vez añadidas al flash desde cero es el script [historical_deviation.py](deviation/historical_deviation.py) quien añade cada día la nueva linea para cada nuevo día de todas las series, y lo hace leyendo el archivo [rics.py](rics.py). Por tanto, una vez se añade una nueva serie al flash, es también importante añadir el código al archivo [rics.py](rics.py) para que cada día vaya actualizándose junto con el resto.
   
   Flujo de llamada de funciones: `reform()` $\rightarrow$ `download_full_timeseries()` $\rightarrow$ `process_historic()` $\rightarrow$ `process_raw_data()` $\in$ [historical_deviation.py](deviation/historical_deviation.py)

   El flujo en [historical_deviation.py](deviation/historical_deviation.py) donde la llamada se produce desde el archivo [reform.py](reform.py) sería el siguiente:

   1. La primera función que se llama es `process_raw_data()` que contiene un *DataFrame*, `raw_data`, indexado por fecha, donde cada columna del mismo es procesada por la función `_process_raw_data()`.
   2. La función `_process_raw_data()` toma una *Serie* de valores (columna de *DateFrame*) y la transforma, indexándola con un *multiíndice* que incluye:
      - Los valores originales
      - Las diferencias (tanto absolutas como relativas) entre cada valor algunos valores anteriores
      - El promedio y la desviación típica dentro de una ventana móvil de 20 años.
   
      Esta función llama a su vez a dos funciones adicionales:
      - Función `_compute_offset_dates()`: Se utiliza para definir puntos de referencia en el tiempo con el fin de comparar valores de una serie temporal. Por ejemplo, para ver cómo se compara un valor actual con el día hábil anterior (ayer), el último viernes, una fecha fija relacionada con una crisis, etc.
      - Función `_compute_differences()`: Calcula las diferencias entre los valores originales de la serie temporal y sus valores correspondientes en varias fechas desplazadas. Almacena estas diferencias en una nueva *Serie*, `processed_multicol`. Para ello, esta función llama a su vez a:
         - Función `_compute_difference()`: Calcula las diferencias entre una serie temporal `original` y la misma serie desplazada a diferentes fechas - "offset dates" - `diff_dates`. Calcula tanto la diferencia absoluta (la diferencia simple entre los valores) como la diferencia relativa (la diferencia en relación con el valor desplazado, esencialmente, un cambio porcentual).

2. Archivo [descargar_datos.py](generation/descargar_datos.py):

   Flujo de llamada de funciones: `generate_diary_tables()` $\rightarrow$ `add_row()` $\in$ [historical_deviation.py](deviation/historical_deviation.py)

   El flujo en [historical_deviation.py](deviation/historical_deviation.py) - que es el archivo que añadirá una nueva línea al flash con los datos actualizados - donde la llamada se produce desde el archivo [descargar_datos.py](generation/descargar_datos.py) es el siguiente:

   1. La función que se llama es `add_row()` que a su vez llama a las siguientes funciones:
      - Función `_sanity_check()`: esta función está diseñada para validar datos nuevos antes de añadirlos a un conjunto de datos históricos existente. Realiza varias comprobaciones para detectar errores comunes que podrían causar problemas o inconsistencias.
      - Función `_fill_derivative_values()`: extrae ciertas columnas de tipos de interés de bonos de los datos nuevos. Calcula la diferencia de cada una respecto a la tasa de referencia a 10 años, agregando esos valores como nuevas columnas. Luego ajusta el valor del franco suizo multiplicándolo por la tasa del euro.
      - Función `_compute_offset_dates()` que se utiliza para definir puntos de referencia en el tiempo con el fin de comparar valores de una serie temporal (por ejemplo, para ver cómo se compara un valor actual con el día hábil anterior (ayer), el último viernes, una fecha fija relacionada con una crisis, etc.)
      - Función `_compute_new_differences()`: opera sobre un *DataFrame* indexado por un multiíndice que representa una serie de datos sobre los cuales se calculan diferencias entre nuevos datos introducidos `new_chunk_df` y datos históricos `historic_df`. La función modifica `new_chunk_df` insertándole las diferencias calculadas directamente en su estructura multiíndice.

      Luego se llaman a varias funciones que permiten calcular medias rodantes y medias expansivas una vez introducidos los nuevos valores. Estas funciones es necesario utilizarlas porque los dataframes no permiten calcular estos valores directamente:

      - Función `_update_rolling_mean()`
      - Función `_update_rolling_std()`
      - Función `_update_expanding_mean()`
      - Función `_update_expanding_std()`

### Funcionamiento de la creación de tablas en el documento Word: archivo [generar_tablas_word.py](generar_tablas_word.py)

La función `fill()` dentro del archivo [generar_diario.py](generar_diario.py) para poder completar las tablas en el documento Word, antes tiene que llamar a la función `generate()` dentro del archivo [generar_tablas_word.py](generar_tablas_word.py) que se ocupa de la generación de estas tablas.

La función `generate()` crea y formatea una tabla compleja en un documento Word a partir de datos almacenados en archivos Feather, usando la estructura y reglas definidas en "table_dict". Organiza cabeceras, índices y contenido, aplicando estilos y guardando el resultado. Para ello llama a su vez a las siguientes funciones:
1. Función `_generate_header()`: construye la fila superior del encabezado de la tabla en Word, donde cada bloque de columnas está representado por una celda fusionada que ocupa el espacio necesario. El texto del bloque se centra y se le aplica un tamaño de fuente adecuado para resaltar.
2. Función `_fill_column_name()`: coloca los nombres de las columnas del DataFrame en la fila correspondiente de la tabla del documento Word, ajustando el formato y la alineación para que la tabla sea clara y estética, considerando si la tabla tiene orientación horizontal o no.
3. Función `_get_block_titles()`: es una función simple que extrae y devuelve los títulos (nombres) de los bloques para usarlos en otras partes del código, como en cabeceras o agrupaciones.
4. Función `_get_block_locs()`: prepara las coordenadas para seleccionar bloques de columnas o filas en un DataFrame con MultiIndex, adaptándose a si la tabla es horizontal o vertical
5. Función `_fill_index_names()`: escribe los nombres de índice en la primera columna de una tabla Word, adaptándose a la orientación horizontal o vertical, y añade separadores visuales si están habilitados para mejorar la legibilidad y organización.
6. Función `_fill_content()` se encarga de rellenar el contenido numérico de una tabla dentro de un documento Word usando datos de un DataFrame principal ("table") y un DataFrame de desviaciones ("deviation_table"). Además, aplica formatos condicionales y estilos, y puede insertar separadores visuales para organizar mejor la tabla. Para todo ello, llama a su vez a las siguientes funciones:
   
   6.1. Función `_round()`: recibe un número ("raw_value") y un número de decimales ("decimals"), y devuelve una cadena ("str_value") con el número redondeado y formateado para que tenga un aspecto legible y adaptado a formatos numéricos europeos (por ejemplo, usando coma como separador decimal y punto como separador de miles).

   6.2. Función `_is_zero()`: chequea si el valor numérico en formato texto es cero (ignorando separadores de miles o decimales representados con comas). Para eso: quita las comas, extrae los caracteres únicos y comprueba que solo quede el carácter "0".

   6.3. Función `_unit()`: asegura que cada valor numérico tenga la unidad adecuada, ya sea la que se pasa directamente o, si no se especifica, la que corresponde a la fila en la tabla.

   6.4. Función `_deviation()`: evalúa si un valor se desvía significativamente (más que un umbral) según una tabla de desviaciones. Si es así, pinta la celda con un color que depende de cuánto se desvíe y si el valor es “positivo” o “negativo” según el criterio dado. Para ello llama a su vez a las siguientes funciones:     
      * Función `_compute_colors()`: genera un código de color en formato hexadecimal basado en un valor de desviación ("dev_ratio"), indicando visualmente si la desviación es "buena" o "mala" (según el parámetro "positive").
      * Función `_color_cell()`: colorea una celda en una tabla de Word con un color específico y cambia el color del texto para mantener el contraste y la legibilidad. Para ello llama a la siguiente función:

         * Función `_is_bright()`: evalúa si un color es claro o brillante para poder decidir, por ejemplo, qué color de texto poner encima (negro si es brillante, blanco si es oscuro), ayudando a mejorar la legibilidad

   6.5. Función `_color_number()`: cambia el color del texto dentro de una celda específica de una tabla en un documento de Word, según el valor numérico que recibe y un criterio de si valores positivos se consideran buenos o no.

   6.6. Función `_separate_cell()`: añade una línea doble en el borde inferior de una celda específica dentro de una tabla de un documento Word, para crear una separación visual entre filas.

***
---
***Resumen***: 
* [generar_diario.py](generar_diario.py) se ocupa sobre todo de 2 cosas: (1) llamar al archivo de descarga de datos vía reuters y (2) rellenar las tablas del Word a partir de la tabla de datos ya descargada.

* [descargar_datos_eikon.py](descargar_datos_eikon.py) se ocupa de la descarga, manipulación y análisis de los datos en sí. Para ello necesita llamar al archivo [historical_deviation.py](historical_deviation.py) que es el que se ocupa de la manipulación y análisis de los datos.

***
---

### Funcionamiento del flujo de archivos al descargar datos

* Los archivos `historic_{fecha}.feather` contienen datos de cierre de mercado desde el 31/12/2007 hasta el día laborable inmediatamente anterior a `fecha`

* El archivo `flash.feather` generado hoy contiene los datos de cierre de mercado hasta ayer (es decir, los incluidos en `historic_{hoy}.feather`) más el dato de mercado del momento en que se ejecuta [generar_diario.py](generar_diario.py)

El programa, partiendo del archivo de datos consolidados hasta anteayer (i.e., datos de cierre de mercado hasta t-2 incluidos) que sería `historic_{ayer}.feather`, crea dos nuevos archivos: 

   1. `historic_{hoy}.feather` con datos consolidados hasta ayer incluido.
   2. `flash.feather` con datos consolidados hasta ayer incluido más el dato de mercado del momento en que ejecuta [generar_diario.py](generar_diario.py) (sobreescribiendo al archivo flash anterior) que es el que se utiliza cada día para crear el diario en Word.

![Flujo](docs/flow.png)

### Funcionamiento del archivo [mock.py](sources/mock.py) para la generación de datos falsos pero realistas ("mock" = simulación) que permitan la ejecución del sistema cuando no se tiene acceso a Reuters (eikon)

Básicamente este archivo genera primero un DataFrame como el flash - y luego un archivo `.feather` que guarda - con valores aleatorios pero realistas basados en datos históricos previos.

El flujo de ejecución del archivo es el siguiente:

1. Preparamos la lista de RICs (los códigos de los distintos activos) transformando un diccionario anidado de RICs en uno plano.
2. Cargamos el último fichero `.feather` `historic_{date}.feather` con los últimos datos que fueron descargados vía Reuters. Este archivo servirá para calcular la base, promedio y varianza histórica sobre la cual se simularán los datos actuales de forma realista.
3. Preparamos la fecha actual. Tomamos la fecha actual, calculamos la fecha previa y convertimos la fecha actual en string para utilizarla como índice.
4. Generamos datos aleatorios a partir de los siguientes valores:
   
   4.1. `base`: valor del RIC (código) del día anterior.
   
   4.2. `loc`: promedio de la diferencia diaria (rolling average) del día anterior.
   
   4.3. `scale`: varianza de la diferencia diaria (rolling variance) del día anterior.

   Para cada código el valor actual se calcula como la base (valor previo) más un número aleatorio normalmente distribuido con media `loc`y desviación estándar `scale`:
   
   `data_dict[ric] = base + np.random.normal(loc=loc, scale=scale)`

   Esto permite que los datos mock parezcan reales, siguiendo la tendencia y volatilidad histórica.

5. Creamos un DataFrame con un índice de fecha y columnas para cada RIC:

   `new_data:pd.DataFrame = pd.DataFrame(index=[date], data=data_dict)`

6. Guardamos el DataFrame en formato `.feather` para uso posterior con nombre `eikon_data_YYYY-MM-DD.feather`. La función devuelve el DataFrame generado.

#### La función `download_data()` dentro del archivo [generar_diario.py](generar_diario.py) decide si descarga los datos de Reuters (si funciona) o produce una simulación vía [mock.py](sources/mock.py)

Esta función es la puerta principal para obtener los datos diarios que luego se usarán para crear tablas y gráficos.

Dependiendo de la situación, puede:

1. Descargar datos reales desde Eikon/Refinitiv, si Eikon está activo y `mock=False`*.
2. Generar datos simulados desde `mock.py`, si Eikon no está activo o `mock=True`*.

_(*) el archivo [config.yaml](config.yaml) contiene la bandera que permite poner mock como `True` para forzar si se quiere que se utilicen los datos simulados aunque Reuters funcione_

```python
push = False
    if tesoro_tools.check_eikon_is_running() and not mock:
        tesoro_tools.mensaje_telegram(
            "\U00002705 - Diary (BETA): Eikon.exe is running",
            telegram_report,
        )
        tesoro_tools.mensaje_telegram("Downloading from Refinitiv...", telegram_report)
        from sources.eikon import download_new_data as download_data_func
        push = True
    else:
        tesoro_tools.mensaje_telegram(
            "\U0000274c - Diary (BETA): Eikon.exe is not running",
            telegram_report,
        )
        tesoro_tools.mensaje_telegram("Mock download...", telegram_report)
        from sources.mock import download_new_data as download_data_func
``` 
`push` se utiliza para decidir si intentar subir datos (archivo `flash.feather`) a la base datos (solo si es descarga real `push=True`). Si falla no interrumpe el programa, solo muestra un error.

```python
# try to push to the database, to do not make it a fatal error if it is not possible
    if push:
        try:
            import pandas as pd

            from deviation.db_upload import update_database
            update_database(pd.read_feather(historic_path/'flash.feather'))
        except Exception as e:
            print(f"No se pudo hacer push a la base de datos: {e}")
``` 
Después de obtener los datos, llama a `generate_diary_tables()` para producir las tablas del word.

## Tutoriales

### Cómo añadir una nueva serie al histórico mediante el archivo [reform.py](reform.py)

El archivo [reform.py](reform.py) añade nuevas series desde el inicio al archivo flash. Pero la actualización diaria de series (una vez han sido añadidas las que se quiera al flash) la lleva a cabo el archivo [historical_deviation.py](deviation/historical_deviation.py), que para ello tiene que leer los distintos códigos del archivo [rics.py](rics.py), donde debe por tanto añadirse el nuevo código que ha sido añadido desde el incio al flash mediante [reform.py](reform.py).

El archivo a utilizar será [reform.py](reform.py). Concretamente:
1. Dentro del condicional `if __name__ == '__main__':` modificar la lista `new_series` para que contenga la(s) serie(s) a descargar (tickers de Reuters).
2. Ejecutar el script [reform.py](reform.py).
3. Disfrutar de las nuevas series descargadas :)

#### Flujo de ejecución del archivo [reform.py](reform.py)

Se ejecuta la función `reform()`, que toma como parámetro la lista `new_series` con los tickers de Reuters a descargar. Esta función a su vez:
   1. Llama a la función `download_full_timeseries()`, que asimismo:
      1. Llama a la función `download_batched_timeseries()`, que se descarga los datos de reuters "a trozos" y los va guardando en archivos `.csv` temporales.
      2.  Llama a la funcion `unify_batched_timeseries()`, que unifica los `.csv` parciales descargados en un único archivo `trim.feather`.
      3. Realiza los cálculos (desviaciones típicas rodantes, medias rodantes, etc.) sobre cada serie llamando a la función `process_historic()`, creando primero el archivo `trim_no_na.feather` sin los N/A para luego crear el archivo consolidado `full.feather` con las nuevas series y los cálculos realizados sobre ellas en distintas columnas.
   2. Se crea una carpeta nueva `historic_backup` que copia todos los archivos que se encontraran en la carpeta `historic` como copia de seguridad. El programa pide al usuario si desea crear una nueva carpeta `historic_backup_2` (en caso de que ya existiera `historic_backup`) o sobreescribir la que ya existe (`historic_backup`) con la copia de archivos de la carpera `historic`
   3. Concatena las nuevas series del archivo `full.feather` con las ya existentes en el archivo `flash.feather`, creando el archivo `new_flash.feather`.
   4. A partir de este nuevo archivo `new_flash.feather` se generan los archivos `historic_YYYY-MM-DD.feather` que son los necesarios para generar nuevos diarios. 
   
   (*) Los archivos `historic_YYYY-MM-DD.feather` contienen únicamente datos de cierre de mercado. Por ejemplo, el archivo `historic_2025-06-20.feather` contiene todos los datos de cierre de mercado hasta el 19-Jun-2025 incluido.
   
   Por otro lado, si hoy es 20-Jun2025, el archivo `flash.feather` - que es el utilizado para crear el diario cada día - contiene los datos de cierre del archivo `historic_2025-06-20.feather` (datos de cierre hasta el 19-Jun-2025 incluido), más el dato de mercado de la tarde del 20-Jun-2025 del momento en el que se genera el diario.

#### Flujo de ejecución de las funciones auxiliares
- Función `download_batched_timeseries()`:
  1. Divide el rango de fechas a descargar en intervalos más manejables
  2. Descarga los datos de cada intervalo y los va guardando en archivos `.csv` con ayuda de la función `download_new_data()`.
- Función `download_new_data()`:
  1. Descarga los datos de cierre de la serie y el intervalo de fechas especificado.
  2. Limpia y valida los datos descargados (elimina datos en fin de semana, ordena los datos por fecha, etc.)
- Función `unify_batched_timeseries()`: Los datos guardados en los archvios .csv son data frames que se deben unir uno debajo del otro (si corresponden a la misma serie) y uno al lado del otro (si corresponden a la misma serie). Esta función se encarga de esta tarea.
- Función `process_historic()`: llama a la función `process_raw_data()` que es una función propia del módulo [deviation.historical_deviation](deviation/historical_deviation.py). Procesa los datos con los cálculos que se utilizarán más adelante para crear las tablas del diario. (***ver sección correspondiente más arriba***)

### Cómo añadir una nueva serie al diario word generado (tablas y gráficos)

1. Archivo [rics.py](rics.py): Dentro del diccionario `diary_rics` hay una serie de diccionarios, cada uno de los cuales recoge las series a incluir en un *bloque de tabla*. La clave es el código de la serie y el valor, el texto a mostrar en su lugar en la tabla.
   - Añadir la nueva serie al bloque existente que corresponda.
   - Crear un nuevo bloque que contenga la nueva serie.

```python
"BloqueExistente": {
   "LCOc1": "Petróleo Brent",
   "TRNLTTFMc1": "Gas natural",
   ".BCOM": "Bloomberg commodity index" # nueva serie añadida
},
"NuevoBloque": {
   ".BCOM": "Índice BCOM" # nueva serie añadida con otro nombre a mostrar
},
```

   Este archivo [rics.py](rics.py) es llamado dentro del archivo [descargar_datos_eikon.py](descargar_datos_eikon.py), que es donde se descargan los datos para el día concreto en el que se genera el diario. 

1. Archivo [tables.py](tables.py): Contiene una lista de diccionarios que representan una especificación de las tablas del documento.
   - Si se quiere añadir un nuevo bloque a alguna tabla se debe añadir un nuevo elemento a la lista dentro de la clave `blocks` de la tabla correspondiente.
   - En caso de necesitar una especificación de columnas diferente a la del resto de la tabla, quizá sea necesario modificar el archivo [units.py](units.py)

```python
{
   "title": "Titulo de sección", # puede dejarse a ""
   "heading": "Titulo de tabla",
   "file_name": "nombre del archivo a partir del cual se construirá",
   "paragraph": None, # función para generar párrafo automático
   "blocks": [
      {"block_name": "bloque1", "units": units.divisas},
      {"block_name": "NuevoBloque", "units": units.divisas},
   ],
   "block_sep": True, # separación visible entre bloques
   "axis": 0, # concatenación de bloques en vertical
}
```

2. Archivo [units.py](units.py): Está compuesto de una serie de variables, cada una de las cuales representa una especificación de las columnas de un bloque de tabla. Varios bloques de tabla (incluso de diferentes tablas) pueden utilizar una misma especificación de columnas.
   - De ser necesario para nuestros propósitos con la nueva serie, puede crearse una nueva.
     - Un ejemplo representativo de esto es el bloque de `Volatilidad europea`. Mostramos a continuación un extracto de cada uno de los ficheros involucrados.

```python
# rics.py
"Volatilidad europea": {
   ".V2TX": "VSTOXX",
},
```

```python
# tables.py
{
   "title": "Renta variable",
   "heading": "Variación diaria de los principales índices europeos",
   "file_name": "Bolsas_europeas",
   "paragraph": None,
   "blocks": [
      # ...
      # resto de bloques...
      {"block_name": "Volatilidad europea", "units": units.volatilidad}, # referencia a units.py
   ],
   "block_sep": True,
   "axis": 0,
},
```

```python
# units.py
volatilidad = [
   {
      "col_name": "Último dato",
      "loc": ("no", "absolute", "value"), # índice donde buscar en el flash
      "scale": 1, # valor por el que multiplicar
      "unit": "%", # unidad a mostrar
      "round": 1, # decimales a mantener
      "colors": False, # ¿color neutral o rojo/verde?
      "deviations": False, # sombrear si es anómalo
      "positive_good": None, # ¿pintamos los positivos de verde o de rojo?
   },
# ...
# resto de columnas
]
```

3. Archivo [paragraphs.py](paragraphs.py): se define el texto que aparecerá en el archivo word. No es necesario modificar nada si no se quiere añadir o quitar nada del texto que saldrá plasmado encima de cada tabla.
4. Archivo [generar_diario.py](generar_diario.py): al ejecutarlo, como se muestra al inicio de esta página, se lleva a cabo el siguiente proceso:
   1. proceso de descarga de datos de reuters **para el día concreto**.
      - Por eso, para nuevas series, es necesario seguir el proceso anterior de añadir nuevas series, para tener los datos pasados **desde el 31/12/2007**, y no solo el de hoy.
   2. Llamada a la función `fill()`: a través de un bucle `for` que recorre la lista de tablas del archivo [tables.py](tables.py) y *renderiza* cada una de ellas haciendo uso del módulo [generar_tablas_word](generar_tablas_word.py) (***ver sección correspondiente más arriba***)
   3. Llamada a funciones `..._plots()` definidas dentro de [generar_diario.py](generar_diario.py), estas funciones crean los gráficos debajo de las tablas
      - Pueden ser simples, como `divisas_plots()`, o dobles, como `bolsas_plots()` o `divisas_dobles_plots()`

### Cómo añadir una nueva serie al histórico basada en cálculos de series ya existentes mediante el archivo [reform.py](reform.py)

El archivo [reform.py](reform.py) añade también nuevas series desden el inicio que sean cálculos a partir de series ya existentes en el flash, mediante la función `add_derivate_series()`. Pero la actualización diaria de series (una vez han sido añadidas las que se quiera al flash) la lleva a cabo el archivo [historical_deviation.py](deviation/historical_deviation.py). En este caso no sirve el archivo [rics.py](rics.py) porque hemos añadido una transformación de series existentes, y por tanto hay que añadir el cálculo / transformación en la función `_fill_derivate_values`

Los pasos a seguir serían los siguientes:

1. En el archivo [reform.py](reform.py) añadir una nueva serie que calcule, por ejemplo, la prima de BBVA a partir de columnas ya existentes en el flash (en este caso la serie no se añade desde origen, sino desde una fecha concreta que indicamos):

```python
# archivo: reform.py
def add_derivate_series():
    """
    Esta función está hecha para añadir al flash columnas adicionales calculadas a partir de columnas ya existentes.

    Es provisional hasta que se complete la adopción de tesorotools

    Cada vez que quiera hacerse debe modificarse parte de este código para que todo quede acorde
    """
    old_historic: pd.DataFrame = pd.read_feather(DEFAULT_HISTORIC_PATH / "flash.feather")

    ####
    ####
    # prima bbva-sabadell

    cotizaciones = old_historic.loc[(slice(None), 'no', 'absolute', 'value'), ["BBVA.MC","SABE.MC"]]
    cotizaciones.index = cotizaciones.index.get_level_values(level=0)

    prima = pd.Series(index=cotizaciones.index)

    prima.loc['2024-04-29'] = 30
    prima.loc['2024-04-30': '2024-09-30'] = ((cotizaciones["BBVA.MC"]) / (4.83 * cotizaciones["SABE.MC"]) - 1) * 100
    prima.loc['2024-10-01': '2025-04-08'] = ((cotizaciones["BBVA.MC"]+0.29) / (5.0196 * cotizaciones["SABE.MC"]) - 1) * 100
    prima.loc['2025-04-09': '2025-08-28'] = ((cotizaciones["BBVA.MC"]+0.7) / (5.3456 * cotizaciones["SABE.MC"]) - 1) * 100
    prima.loc['2025-08-29':] = ((cotizaciones["BBVA.MC"] + 0.7) / (5.5483 * cotizaciones["SABE.MC"]) - 1) * 100
    prima.name = 'PRIMA_BBVA_SABADELL'
    prima_df = prima.to_frame()
    prima_df = deviation.historical_deviation.process_raw_data(prima_df)
    ####
    ####

    if 'PRIMA_BBVA_SABADELL' not in old_historic.columns:
        new_historic: pd.DataFrame = pd.concat([old_historic, prima_df], axis=1)
    else:
        new_historic: pd.DataFrame = old_historic.copy()
        new_historic.loc[:,'PRIMA_BBVA_SABADELL'] = prima_df['PRIMA_BBVA_SABADELL']
        
    
    # new_historic.index.get = pd.to_datetime(new_historic.index)
    new_historic.to_feather(DEFAULT_HISTORIC_PATH / "new_flash.feather")
    # make it ready to work
    # remember, the file with a date in its name, only contains data until the (business) day before
    dates: list[str] = list(
        new_historic.index.get_level_values(level=0)
        .strftime(DATE_FORMAT)
        .drop_duplicates()
        .values[-6:]
    )
    for idx, date in enumerate(dates[:-1]):
        new_historic.loc[
            (slice(None, date),),
            :,
        ].to_feather(DEFAULT_HISTORIC_PATH / f"historic_{dates[idx + 1]}.feather")

[...]

if __name__ == "__main__":
    # new_series: list[str] = [".BCOM"]  # put the new series to add here
    # reform(new_series)
    add_derivate_series()
    pass
```

2. En este caso, para la actualización diaria de la serie, el archivo [historical_deviation.py](deviation/historical_deviation.py) no puede coger ningún código concreto en el archivo [rics.py](rics.py) porque estamos haciendo una transformación a partir de series ya existentes; por tanto, debemos incluir el cálculo en la función `_fill_derivate_values` en [historical_deviation.py](deviation/historical_deviation.py) para que cada día se actualice la serie llevando a cabo este cálculo:

```python
# archivo: historical_deviation.py
def _fill_derivate_values(new_chunk_df: pd.DataFrame):
    table_dict: dict[str, str] = diary_rics["Tipos de interés bono a 10 años"]
    target_data = new_chunk_df.get(table_dict.keys(), None)

    if target_data is None:
        return

    for ric in target_data.loc[:, target_data.columns != "DE10YT=RR"].keys():
        diff_ric = f"{ric}_DIFF"
        new_chunk_df.loc[:, diff_ric] = (
            new_chunk_df.loc[:, ric] - new_chunk_df.loc[:, "DE10YT=RR"]
        )

    # franco suizo
    new_chunk_df.loc[:, "CHF="] = (
        new_chunk_df.loc[:, "CHF="] * new_chunk_df.loc[:, "EUR="]
    )

    return
    # prima bbva sabadell
    new_chunk_df.loc[:, "PRIMA_BBVA_SABADELL"] = ((new_chunk_df.loc[:,"BBVA.MC"] + 0.7) / (5.5483 * new_chunk_df.loc[:,"SABE.MC"]) - 1) * 100
```
3. El paso 1 y 2 permite actualizar el archivo flash, que es el archivo base con todos los datos que se pueden utilizar en el report. Para añadir nuevas tablas, gráficos, etc. ver el flujo descrito en la sección previa: `Cómo añadir una nueva serie al diario word generado (tablas y gráficos)`

### Cómo subir el archivo flash a la base de datos del servidor para su uso por el visualizador de series (streamlit)

#### Módulo db_upload: estructura de funciones que contiene el módulo
Este módulo se encarga de subir automáticamente datos de series temporales a una base de datos PostgreSQL, usando como referencia una jerarquía definida en un archivo YAML (`dimensions.yaml`).

Concretamente:
- Lee la configuración de la base de datos (`database.yaml`)
- Lee una jerarquía de dimensiones y métricas (`dimensions.yaml`)
- Inserta o actualiza:
   - La jerarquía (`hierarchy`)
   - Las métricas (`metrics`)
   - Los valores de las métricas por fecha (`values`)
- Puede:
   - Subir solo los últimos datos (`update_database`)
   - Volver a subir todo el histórico (`reupload_all`)

Primer de todo definimos el directorio donde está el módulo, para poder leer los archivos YAML que necesitamos.
```python
HOME: Path = Path(__file__).parent
```
A continuación cargamos la configuración de conexión a la base de datos PostgreSQL
```python
with open(HOME / 'database.yaml', 'r', encoding='utf-8') as f:
    DB_CONFIG = yaml.safe_load(f)
```
Las funciones que contiene el módulo son las siguientes:

1. `upload_series(row, cur, yaml_data, date)`:
   
   1.1. **Propósito**: inserta o actualiza los valores de una fila del DataFrame en la tabla `values` (el nombre de la tabla PostgreSQL que almacena la serie temporal. Contiene `(date, value, metric_id, value_meta)`), siguiendo la jerarquía definida en el YAML. Es la función que sube los valores a la base de datos; en resumen, es una función recursiva que traduce una estructura YAML jerárquica en inserciones de datos.
   
   1.2. **Parámetros**:

      - `row`: una fila del DataFrame (una fecha concreta)
      - `cur`: cursor de PostgreSQL
      - `yaml_data`: parte (o todo) del árbol de jerarquía
      - `date`: fecha asociada a la fila

   1.3. **Funcionamiento**:

      - Recorre recursivamente el YAML:
         - Si el valor es un `dict`, sigue bajando niveles
         - Si no, ha llegado a una métrica final
      - Busca la métrica en la tabla `metrics`
      - Si existe:
         - Inserta el valor en `values`
         - Si ya existe (`metric_id, date`), lo actualiza (`ON CONFLICT`)

2. `update_database(df)`: optimiza la carga subiendo solo los dos últimos datos, no todo el histórico del flash (dataframe). Llama a `upload_series` para subir esos datos a la base de datos.

   2.1. **Funcionamiento**:

      - Obtiene las dos últimas fechas disponibles.
      - Filtra:
         - Solo esas fechas
         - Solo las columnas `('no', 'absolute', 'value')`
      - Aplana el índice para que el índice sea solo la fecha
      - Carga `dimensions.yaml`
      - Conecta a PostgreSQL
      - Itera fila por fila y llama a `upload_series` para subir los datos a la base de datos. Para cada fecha:
         - se recorre todo el árbol de `dimensions.yaml`
         - para cada métrica
            - se busca su `metric_id`
            - se inserta o actualiza
      - Hace `commit` y cierra la conexión

3. `reupload_all()`: sube directamente todo el flash (dataframe) a la base de datos (y no únicamente las dos últimas fechas)

   3.1. **Funcionamiento**:

      - Leemos el archivo feather flash con las series de datos:.
      - Filtra solo las columnas `('no', 'absolute', 'value')`
      - Lee `dimensions.yaml`
      - Conecta a PostgreSQL
      - Recorre todas las fechas y las filas y llama a `upload_series` para subir los datos a la base de datos.
      - Hace `commit` y cierra la conexión

4. `get_or_create_hierarchy(cur, name, parent_id)`: garantiza que un nodo de jerarquía exista en la tabla `hierarchy`. Evita duplicar nodos de jerarquía.

   4.1. **Funcionamiento**:

      - Busca un nodo con:
         - `name`
         - `parent_id` (permitiendo `NULL`). Esto permite comparar correctamente valores `NULL`.
      - Si existe → devuelve su id
      - Si no existe → lo crea y devuelve el nuevo id

5. `process_hierarchy(cur, data, parent_id=None)`: inserta o actualiza toda la jerarquía de dimensiones y métricas en la base de datos. Básicamente convierte un archivo YAML en: (1) Árbol en `hierarchy`; (2) Hojas en `metrics`

   5.1. **Funcionamiento**:

      - Recorre recursivamente el YAML
      - Si el valor es un `dict`:
         - Crea/recupera el nodo en `hierarchy`
         - Llama recursivamente
      - Si es una métrica:
         - Actualiza o inserta en `metrics`
         - Asocia:
            - `hierarchy_id`
            - `dimensions`

6. `main()`: simplemente se ocupa de sincronizar solo la jerarquía, sin subir datos.

   6.1. **Funcionamiento**:

      - Lee `dimensions.yaml`
      - Conecta a la base de datos
      - Llama a process_hierarchy
      - Guarda los cambios

A pesar de tener todas estas funciones, únicamente se ejecutaría en este momento el `reupload_all()` si ejecutáramos este módulo.

Sin embargo, no es así como funciona en este momento este módulo. La llamada a este módulo proviene en este momento del [generar_diario.py](generar_diario.py) que llama directamente a `update_database(df)` quien a su vez utiliza la función `upload_series` para subir los datos a la base de datos. Es decir, en este momento cada vez que se ejecuta el diario, subimos a la base de datos las dos últimas fechas del flash actualizado. 

#### Flujo de ejecución para subir los nuevos datos del flash a la base de datos: de generar_diario.py a db_upload.py

1. Dentro del módulo [generar_diario.py](generar_diario.py) y dentro de la función `download_data()` llamamos a la función `update_database()` del módulo [db_upload.py](db_upload.py). La entrada de esta función es un dataframe; éste dataframe es el flash con todos los datos. 

```python
# try to push to the database, to do not make it a fatal error if it is not possible
    if push:
        try:
            import pandas as pd

            from deviation.db_upload import update_database
            update_database(pd.read_feather(historic_path/'flash.feather'))
        except Exception as e:
            print(f"No se pudo hacer push a la base de datos: {e}")
```
2. La función `update_database()` del módulo [db_upload.py](db_upload.py) se ocupa de cargar los nuevos datos a la base de datos. Optimiza esta carga subiendo solo los dos últimos datos, no todo el histórico del flash (dataframe). Llama a `upload_series` para definir la subida de esos datos a la base de datos.

3. `upload_series(row, cur, yaml_data, date)`: se ocupa de la inserción de los valores de una fila del DataFrame en la tabla `values` (el nombre de la tabla PostgreSQL que almacena la serie temporal. Contiene `(date, value, metric_id, value_meta)`), siguiendo la jerarquía definida en el YAML. Es la función que sube los valores a la base de datos; en resumen, es una función recursiva que traduce una estructura YAML jerárquica en inserciones de datos.
