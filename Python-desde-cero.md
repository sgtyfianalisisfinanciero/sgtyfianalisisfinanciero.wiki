## Instalación

Los procesos de instalación siempre son tediosos y problemáticos, lo bueno es que solo hay que hacerlos una vez.
> Se recomienda el uso de un asistente de inteligencia artificial para resolver dudas y completar los detalles que hayamos omitido.

**Advertencia**: Es posible que algunos de los enlaces que se mostrarán a continuación estén bloqueados. En tal caso, es necesario acceder a ellos desde fuera de la *intranet*.

### *Python*
La forma más sencilla de instalar *Python* es a través de [*uv*](https://docs.astral.sh/uv/#highlights).
> Veremos qué es *uv* exactamente más adelante, de momento, permitámonos ese salto de fe.

#### Instalación de *uv*
1. Abrimos una *Powershell*
2. Introducimos el siguiente comando:
```powershell
powershell -ExecutionPolicy ByPass -c "irm https://astral.sh/uv/install.ps1 | iex"
```
3. Cerramos la *Powershell*

- Este último paso es necesario para que *uv* se añada al *path*. [¿Qué demonios es el *path*?]()

#### Instalación de *python*
1. Abrimos una *Powershell*
2. Introducimos el comando:
```powershell
uv python install
```

Este comando instalará la última versión de *python* disponible

#### Comprobación final
- Introducir el comando `python[version]`, en la una *powershell*, sustituyendo `[version]` por la versión instalada, por ejemplo, `python3.14`.
    - Este comando debería abrir una *sesión interactiva* (o [*REPL*](https://es.wikipedia.org/wiki/REPL)) de *python*. Podemos salir de ella pulsando `Ctrl+Z`.
### *Visual Studio Code*

Ya tenemos instalado *python*. Ahora solo queda teclear nuestros programas.
- Podríamos simplemente hacerlo con el *notepad*, pero nos dejaríamos los ojos.
    - Una solución a esto son los editores de código, que nos proporcionan, entre otras cosas:
        - Autocompletado de código
        - Integración con asistentes de inteligencia artificial
        - Resaltado de sintaxis

Uno de los editores más utilizados actualmente es [*Visual Studio Code*](https://code.visualstudio.com/). Podemos descargarlo e instalarlo desde su página web sin contratiempos.
## Uso básico
### *Visual Studio Code*
- Lo recomendable para empezar a trastear es crear una carpeta (e.g. `pruebas_python`) donde iremos almacenando los archivos relacionados con nuestras pruebas.
    - A ser posible, esta carpeta debería ser *local*, es decir, lejos de las zarpas de *OneDrive* y similares.
#### Carpetas de referencia
Lo primero que hay que hacer cuando abrimos *Visual Studio Code* es proporcionarle una *carpeta de referencia*, que en nuestro caso sería la carpeta designada para trastear. Para hacer esto, hay dos alternativas:
- A través del menú superior: `File`, `Open Folder`
- A través del atajo de teclado: `Ctrl+K+O`

Es posible que se nos pregunte si confiamos en los autores de la carpeta, a lo que deberemos responder que **sí** (la hemos creado nosotros).
#### Creación de ficheros
En la parte izquierda de la pantalla hay un panel denominado *explorer*, donde se mostrarán todos los archivos que haya dentro de la carpeta en cada momento.
- Hay disponibles dos iconos que nos permiten crear ficheros y subcarpetas fácilmente.
    - Un buen ejercicio en este punto sería crear un archivo de *python*, y llamarlo, por ejemplo, `main.py`
> La extensión `.py` es la típica de los archivos escritos en lenguaje *python*

> Los archivos de *python* no son más que archivos de texto plano, no tienen más misterio

- Una vez creado el archivo, podremos editarlo en el panel principal de *Visual Studio Code*
    - Por ejemplo, podemos escribir `print('Hello world!')`, que es código *python* válido.
    - Es posible que, en cuanto creemos el archivo, nos salte un *pop-up* sugiriéndonos que instalemos la extensión de *python* recomendada, dejémos esto para más adelante.
- Creado el archivo `main.py`, podemos ejecutarlo. Para ello:
    - Abrimos una *terminal* en *Visual Studio Code*, ya sea mediante el menú superior (`Terminal`, `New Terminal`) o mediante el atajo de teclado (`Ctrl+Shift+ñ`). Esto es equivalente a abrir una *powershell*, la única diferencia es que está integrada dentro de *Visual Studio Code*, para mayor comodidad.
    - Introducimos el comando `python[version] main.py`, sustituyendo `[version]` por lo que corresponda, claro.

#### Instalación de extensiones

*Visual Studio Code* nos ofrece, de base ciertas facilidades, pero podemos instalar *extensiones* para hacer nuestra vida más cómoda, por ejemplo:
- De base, tenemos cierto *resaltado de sintaxis* (las palabras clave aparecen de otro color) al escribir código python, pero no tenemos *autocompletado* de código ni advertencias de posibles errores.
- Sin extensiones, debemos ejecutar nuestro código manualmente en una terminal, no podemos simplemente "*darle al play*"

Desde el icono formado por cuadrados en la barra lateral izquierda podemos acceder al *mercado de extensiones*, desde el cual es muy recomendable instalar la extensión oficial de *python*.
- Si nos fijamos, ahora aparecen iconos nuevos, como un botón de *play* en la parte superior.
    - Al darle al *play*, automáticamente se abre una terminal con el siguiente comando ya introducido:
```powershell
& [ruta/al/interprete/de/python.exe] main.py
```
- También, en la parte inferior, aparece la versión de *python* que se está utilizando.
    - Esto en realidad es una forma amigable para el usuario de escribir `[ruta/al/interprete/de/python.exe]`

### *Python*
- Hay infinidad de recursos para aprender *python* (además de los asistentes de inteligencia artificial).
    - Recomendamos usarlos como referencia *durante el proceso de resolución* de un problema que se nos haya planteado, y no como paso previo a atacarlo.
- Dejamos aquí una recopilación de algunos de los recursos que consideramos de mayor utilidad:
    - [Real Python](https://realpython.com/): web de artículos que explican conceptos en profundidad
    - [Corey Schafer](https://www.youtube.com/@coreyms): *youtuber*, explicación detallada de conceptos básicos
    - [Arjan Codes](https://www.youtube.com/@ArjanCodes): *youtuber*, explicación detallada de buenas prácticas
    - [Indently](https://www.youtube.com/@Indently): *youtuber*, vídeos cortos. Conceptos y novedades
    - [InfoWorld](https://www.youtube.com/@InfoWorld): *youtuber*, conceptos avanzados y novedades.
    - [mCoding](https://www.youtube.com/@mCoding): *youtuber*, conceptos avanzados. Vídeos largos y densos.

## Librerías externas
Con *python* a palo seco, o [*python vanilla*](https://en.wikipedia.org/wiki/Vanilla_software), si queremos usar la jerga informática, no llegaremos muy lejos en las tareas más habituales de *análisis de datos*. Necesitamos de *librerías externas*.

Algunos ejemplos de librerías externas que nos serán de utilidad son:
- *numpy*: Para todo tipo de algoritmos eficientes de cálculo numérico.
- *pandas*: Para todo tipo de manipulaciones con datos tabulares (tablas), también llamados *dataframes*.
- *openpyxl*: Para lectura y escritura de archivos tipo *excel*.
- *pyarrow*: Para lectura y escritura de archivos tipo [*feather*](https://github.com/wesm/feather).
- *python-docx*: Para lectura y escritura de archivos tipo *word*.
- *matplotlib*: Para generación de gráficos a partir de datos.
- *PyYAML*: Para lectura de archivos [*yaml*](https://es.wikipedia.org/wiki/YAML) (útiles para configuración)

### Instalación de librerías externas *globalmente*
### Entornos virtuales
## Control de versiones
En ocasiones queremos hacer cambios a nuestro código, pero esto implica:
- Posibilidad de *romper* código que ya funciona
- Posibilidad de *embarrarnos* en el proceso de cambio y dejar el código en un estado inconsistente.

Para solucionar estos y otros problemas se desarrollaron los [*sistemas de control de versiones*](https://en.wikipedia.org/wiki/Version_control).

El sistema de control de versiones más usado en la actualidad es [*git*](https://git-scm.com/).
### Instalación de *git*
- Podemos instalar *git* desde su [*página oficial*](https://git-scm.com/).
    - En el proceso de instalación nos aparecen multitud de opciones apabullantes. Sencillamente démosle a *siguiente*, las opciones por defecto están bien.
- Para aprender a usar *git*, recomendamos nuestra [*guía introductoria*]().

## Análisis de datos
### Problemas comunes
### *tesorotools*
## Crear un nuevo proyecto

Cuando queremos crear un nuevo proyecto en Python, la mayoría de los ficheros estarán en nuestro local (C://) para no colapsar con ficheros la carpeta compartida; dentro de la carpeta compartida guardaremos sobre todo las bases de datos a utilizar y los productos que creemos en nuestro análisis. La manera de interactuar entre todos en un proyecto será a través de Github, que permitirá tanto subir como bajar los proyectos a nuestro local, desde donde trabajaremos individualmente, y guardar los resultados directamente en la carpeta compartida para que todos puedas acceder. El control de cambios se hará a través de Github.

### Crear un nuevo proyecto en local (C://)

Por tanto, primero de todo tenemos que crear una carpeta en nuestro local (por ejemplo en "Documentos") que será donde guardaremos todos los archivos relacionados con nuestro nuevo proyecto.

Una vez hayamos creado esta carpeta, entraremos a ella a través de Visual Studio Code

> **File** >> **Open Folder...**
> Seleccionar la carpeta con nuestro nuevo proyeco, por ejemplo: carpeta `proyecto_1`

Abrimos la terminal de Visual Studio Code (`Ctr + ñ`) e inicializamos el proyecto utilizando los comandos de `uv`

`uv init`  Inicializará el proyecto creando la estructura básica de carpetas y archivos

A continuación tenemos que instalar las librerías necesarias a utilizar en el proyecto (si las sabemos de antemano, sino siempre podemos ir instalándolas mientras tengamos que ir utilizándolas). Por ejemplo, podríamos utilizar estas librerías: `uv add docx-python tesorotools-python pandas openpyxl`

Por la propia estructura del proyecto (ver la sección correspondiente más abajo), algunos ficheros se tendrán que importar como si fueran paquetes para su ejecución en el fichero `main.py`; serán sobre todo los ficheros de análisis, que están dentro de la carpeta `src >> proyecto_1 >> analysis`. Para poder tratarlos como paquetes importables que puedan leerse, es necesario incializarlos utilizando el siguiente comando (hay un punto al final del comando): `uv pip install -e .`

Como se muestra en la sección de entornos virtuales, es importante escoger el entorno virtual correcto. Dentro de Visual Studio Code, en la esquina inferior derecha, se permite escoger el entorno virtual adecuado asociado al presente proyecto, que será sobre el que deba trabajarse.

`uv init` habrá creado dentro de la estructura básica de ficheros y carpetas, un archivo `.gitignore` que contiene todos aquellos archivos a ignorar cada vez que subamos el proyecto a Github. De esta forma, evitamos subir archivos que no son relevantes o que no es necesario ir subiendo y bajando. Para ignorarlos, es necesario añadirlos al archivo `.gitignore`:

```
# Python-generated files
__pycache__/
*.py[oc]
build/
dist/
wheels/
*.egg-info

# Virtual environments
.venv

# Other ignorable files
*.png
*.xlsx
*.pdf
*.docx
*.feather
*.csv

# Shortcuts
*.lnk
```

Ahora mismo tenemos la estructura súper básica del proyecto creada (vía `uv init`); nos falta añadir ciertas carpetas para realmente tener la estructura de carpetas adecuada. Es lo que veremos en el esquema de la próxima sección. Más tarde veremos que la carpeta compartida también tiene que tener una estructura concreta de carpetas porque utilizaremos ciertos comandos de `tesorotools-python` para poder acceder a los archivos que se encuentran en la misma.

### Crear la estructura completa de nuesto proyecto en local (C://)

La estructura básica de nuestro proyecto tiene que parecerse a lo que muestra a continuación.

├── .venv

├── config

│   ├── **databases.yaml** 

├── data 

│   ├── *proyecto_1.lnk*

├── datos

│   ├── **csv_to_feather.py**

├── docs

│   ├── manual_de_uso.pdf

├── report

│   ├── images 

│   ├── tables 

│   ├── **template_1.yaml**

│   ├── **template_2.yaml**

│   └── tesoro.docx 

├── scripts

│   └── **main.py** 

├── src

│   └── analysis_1

│       ├── analysis

│       │   ├──  init .py

│       │   │       │──  **1_****analisis_1.py**

│       │   │       │──  **1_analisis_2.py **

│   └── analisis_2

│       ├── analysis

│       │   ├──  init .py

│       │   │       │──  **2_****analisis_1.py**

│       │   │       │──  **2_analisis_2.py**

│   └── shared

│       │   ├──  init .py

│       │   └── **data_loader.py**

│       │   └── **data_creation.py**

├── .gitignore

├── .python-version

├── **playground.py**

├── pyproject.toml 

├── README.md

└── uv.lock

El detalle de las carpetas es el siguiente:

* La carpeta `config` contiene el archivo `databases.yaml` con la información respecto al acceso directo que `tesorotools-python` utilizará para acceder dentro de la carpetas compartida a los datos.
* La carpeta `data` contiene el acceso directo `proyecto_1.lnk` a la carpeta con los datos dentro de la carpeta compartida (en las secciones posteriores se explicará la estructura que los proyectos deben tener dentro de la carpeta compartida).
* La carpet `datos` contiene un archivo python que transforma los datos originales de su formato original (txt, csv, etc.) a formato .feather, más pequeño y más fácil de tratar que los formatos originales.
* La carpeta `docs` contiene los documentos de interés del proyecto (manual de uso, variables a utilizar, etc.)
* La carpeta `report` es aquella que contiene los archivos necesarios para la creación del documento word con los análisis (tablas y gráficos) que se lleven a cabo en el proyecto:
  * Dentro de la carpeta `tables` se guardarán las tablas en formato `.feather` que se quieran luego poner el documento word
  * Dentro de la carpeta `images` se guardarán las imágenes (principalmente gráficos) que se quieran luego poner en el documento word
  * Los archivos `template.yaml` contienen la información para la creación del documento word (habrá varios templates si quieren crearse varios reports)
  * El archivo `tesoro.dcx` es el archivo word en blanco pero con el formateo correcto estilo tesoro para rellenar con los análisis
* La carpeta `scripts` contiene el archivo `main.py` desde el cual se ejecutan los distintos análisis que se encontrarán dentro de la carpeta `src`, así como la función `generate_report()` será la que produzca el report en formato word.
* La carpeta `src` contiene cada uno de los distintos análisis. Dentro de esta carpeta se pueden crear subcarpetas con distintos bloques de análisis que se lleven a cabo, y puede crearse la carpeta `shared` que contenga archivos de uso compartido en todos los análisis (por ejemplo los archivos `data_creation.py` y `data_loader.py`). Por lo general, estos archivos de análisis, contienen una parte donde guardan los análisis en un excel directamente en la carpeta compartida y una parte donde se guardan las imágenes y/o las tablas en sus respectivas carpetas en caso luego sean utilizadas para crear el report en word.
* `pyproject.toml` es un archivo de configuración usado en proyectos de Python para definir información del proyecto y cómo debe ser construido, incluyendo dependencias y herramientas como linters, formatters o sistemas de construcción (por ejemplo, `poetry`, `flit` o `setuptools`). Es una forma estándar de declarar cómo se instala y gestiona un proyecto en Python.
* `uv.lock` es un archivo de bloqueo generado por la herramienta `uv`, un gestor de paquetes y entorno para Python. Contiene una lista exacta de versiones de dependencias que deben instalarse para garantizar entornos reproducibles, es decir, que todos los desarrolladores o entornos usen las mismas versiones de librerías

### Ejemplos de los archivos

Para facilitar la comprensión de los archivos que se mostraban más arriba en la estructura de programa, lo mejor es ver varios ejemplos de los mismos.

1. **databases.yaml**

```
ecepov:
  shortcut: ecepov
  last_year: 2021
panel:
  shortcut: panel
  last_year: 2021
epf:
  shortcut: epf
  last_year: 2022
linkage:
  shortcut: linkage
  last_year: 2021
```

2. **csv_to_feather.py**

```
import pandas as pd
from pathlib import Path

# Current directory is 'datos'
datos_dir = Path(__file__).parent.resolve()

# Output folder
processed_dir = datos_dir / "processed"
processed_dir.mkdir(exist_ok=True)

# Subdirectories to process
subfolders = ["ECEPOVadultos", "ECEPOVhogar", "ECEPOVvivienda"]

for folder_name in subfolders:
    csv_folder = datos_dir / folder_name / "CSV"

    if not csv_folder.exists():
        print(f"⚠️ Warning: Folder not found -> {csv_folder}")
        continue

    for csv_file in csv_folder.glob("*.csv"):
        try:
            # Load CSV with tab separator
            df = pd.read_csv(csv_file, sep="\t")

            # Destination feather file path
            feather_file = processed_dir / (csv_file.stem + ".feather")

            # Save as feather
            df.to_feather(feather_file)

            print(f"✅ Converted: {csv_file.name} -> {feather_file.name}")

        except Exception as e:
            print(f"❌ Error processing {csv_file.name}: {e}")
```

3. **template.yaml**
   Here you can see how both tables and images (graphs) are added to the word report

```
imports:
  image: images
  table: tables

report: !report
  title: !title
    title: Viviendas - Encuesta de Características Esenciales de la Población y las Viviendas

  reg_tenencia_seg_residencia: !section
    title: Regimen de tenencia de la vivienda y segundas residencias en propiedad
    table5: !table
      title: Distribución de hogares según el régimen de tenencia y disponibilidad de segunda residencia en propiedad
    image1.png: !image

  reg_tenencia_ingresos: !section
    title: Regimen de tenencia por ingresos mensuales netos del hogar en intervalos
    table2: !table
      title: Distribución de hogares según el régimen de tenencia por ingresos mensuales netos del hogar

  reg_tenencia_ingresos_%col: !section
    title: Regimen de tenencia por ingresos mensuales netos del hogar en intervalos - % sobre el total de cada columna
    table3: !table
      title: Distribución de hogares según el régimen de tenencia por ingresos mensuales netos del hogar

  reg_tenencia_ingresos_%row: !section
    title: Regimen de tenencia por ingresos mensuales netos del hogar en intervalos - % sobre el total de cada fila
    table4: !table
      title: Distribución de hogares según el régimen de tenencia por ingresos mensuales netos del hogar

  seg_residencia_ingresos: !section
    title: Disponibilidad de segunda residencia en propiedad por ingresos mensuales netos del hogar en intervalos
    table6: !table
      title: Distribución de hogares la disponibilidad de segunda residencia en propiedad por ingresos mensuales netos del hogar
```

4. **main.py**

```
from pathlib import Path

import docx
import pandas as pd
from docx.document import Document
import sys

from tesorotools.database.local import ShortcutDatabase
from tesorotools.render import Report
from tesorotools.utils.config import TemplateLoader, read_config

from planes.analysis.A1_hogares_pension_analysis import hogares_pension_analysis
from planes.analysis.A2_num_pensiones_per_hogar import num_pensiones_per_hogar
from planes.analysis.A3_tipologia_pensiones import tipologia_pensiones
from planes.analysis.A4_pensiones_rangos_edad import pensiones_rangos_edad
from planes.analysis.A5_quintiles_pensiones import quintiles_pensiones

from vivienda.analysis.A1Vivienda_otras_propiedades import propiedades_summary
from vivienda.analysis.A2Vivienda_uso_propiedad import uso_propiedad
from vivienda.analysis.A3Vivienda_uso_propiedad_alquiler import uso_propiedad_alquiler
from vivienda.analysis.A4Vivienda_ingreso_alquiler import ingreso_por_alquiler
from vivienda.analysis.A5Vivienda_valor_propiedad import valor_actual_propiedad
from vivienda.analysis.A6Vivienda_valor_propiedad_alquiler import (
    valor_actual_propiedad_alquiler,
)

from activos.analysis.A1Activos_activos_hogares import activos_hogares

sys.path.append(str(Path(__file__).resolve().parent.parent))
from shared.data_loader import load_eff_data, load_planes_pensiones, eff_modified


# --------------------------
# Define important paths used in the project
# --------------------------
HOME: Path = Path(
    __file__
).parent.parent  # Root directory of the project (two levels up from this file)
CONFIG: Path = HOME / "config"  # Configuration files directory
DATA: Path = HOME / "data"  # Data files directory
REPORT: Path = HOME / "report"  # Reports directory


# --------------------------
# Function: generate_report
# --------------------------


def generate_report(year: int, out: Path, report_yaml: Path, report_name: str):
    """
    Generates and saves a report document for a specific year using a single YAML template.

    Args:
        year (int): The year for which the report is generated.
        out (Path): Output directory path where the report will be saved.
        report_yaml (Path): Path to the YAML file for the report template.
    """

    # Load the base Word document template
    document: Document = docx.Document(
        REPORT / "tesoro.docx"
    )  # Keep this static or make configurable

    # Read the YAML configuration file
    template = read_config(REPORT / report_yaml, loader=TemplateLoader)

    # Extract the Report object
    report: Report = template["report"]

    # Modify the title dynamically
    report.contents[
        "title"
    ]._title += f" (EFF {year})"  # hacky way to customize the title

    # Render the report content onto the document
    document = report.render(document)

    # Save the rendered document
    document.save(out / f"{report_name}_{year}.docx")


# --------------------------
# Main processing function
# --------------------------
def main():
    """
    Main function to load data, run analysis, and generate the pension report.
    """
    # --- FLAGS TO CONTROL WHICH ANALYSIS MODULES TO EXECUTE ---
    run_pensiones_analysis = False
    run_vivienda_analysis = False
    run_activos_analysis = False

    # --- Load EFF database configuration ---
    eff_info = read_config(CONFIG / "databases.yaml")["eff"]
    eff_db: ShortcutDatabase = ShortcutDatabase(
        root_path=DATA, shortcut=eff_info["shortcut"]
    )
    eff_year: int = eff_info["last_year"]  # The latest year available in the database

    # --- Load survey and pension data for the specified year ---
    eff_data: pd.DataFrame = load_eff_data(eff_db, eff_year)
    eff_reset = eff_data.reset_index()
    planes_data: pd.DataFrame = load_planes_pensiones(eff_db, eff_year)
    eff_aportaciones: pd.DataFrame = eff_modified(eff_data)

    # Define output path for saving results (pensiones reports)
    output_path: Path = eff_db.get_products_path(eff_year) / "pensiones"
    output_path_vivienda: Path = eff_db.get_products_path(eff_year) / "vivienda"
    output_path_activos: Path = eff_db.get_products_path(eff_year) / "activos"
    eff_aportaciones.to_feather(output_path / "eff_aportaciones.feather")

    # Define paths for report assets like tables and images
    tables_path: Path = REPORT / "tables"
    images_path: Path = REPORT / "images"

    if (
        run_pensiones_analysis
    ):  # if defined True at the beginning of main(), all these analyses will run
        ####################################
        # ANÁLISIS MÓDULO DE PENSIONES
        ####################################
        # --- ANALYSIS 1: Hogares con/sin plan ---
        hogares_pension_analysis(eff_db, eff_year, eff_data, tables_path)
        # --- ANALYSIS 2: Número de pensiones por hogar ---
        num_pensiones_per_hogar(eff_db, eff_year, eff_reset, tables_path)
        # --- ANALYSIS 3: Tipología de pensiones ---
        tipologia_pensiones(eff_db, eff_year, planes_data, tables_path)
        # --- ANALYSIS 4: Pensionistas, aportaciones y patrimonio por rangos de edad
        pensiones_rangos_edad(eff_db, eff_year, eff_aportaciones, tables_path)
        # --- ANALYSIS 5: Quintiles de aportaciones a pensiones ---
        quintiles_pensiones(eff_db, eff_year, eff_aportaciones, tables_path)

    if (
        run_vivienda_analysis
    ):  # if defined True at the beginning of main(), all these analyses will run
        ####################################
        # ANÁLISIS MÓDULO DE VIVIENDA
        ####################################
        # --- ANALYSIS 1: ¿POSEEN OTRAS VIVIENDAS (SIN CONTAR SU VIVIENDA PRINCIPAL), O SOLARES, O FINCAS, O NAVES, O GARAJES O LOCALES, ETC? ¿CUÁNTAS? ---
        propiedades_summary(eff_data, output_path_vivienda, tables_path)
        # --- ANALYSIS 2: ¿CUÁNTAS PROPIEDADES POSEEN EN CADA UNO DE LOS POSIBLES USOS PRINCIPALES? --- **Not in report yet**
        uso_propiedad(eff_data, output_path_vivienda, tables_path)
        # --- ANALYSIS 3: ¿CUÁNTAS PROPIEDADES EN ALQUILER POSEEN? ---
        uso_propiedad_alquiler(eff_data, output_path_vivienda, tables_path)
        # --- ANALYSIS 4: ¿RECIBE SU HOGAR ALGÚN INGRESO POR EL ALQUILER DE ESTA PROPIEDAD? ---
        ingreso_por_alquiler(eff_data, output_path_vivienda, tables_path)
        # --- ANALYSIS 5: ¿CUÁL ES EL VALOR ACTUAL DE LAS PROPIEDADES (INCLUYENDO TODOS LOS USOS POSIBLES)? --- **Not in report yet**
        valor_actual_propiedad(eff_data, output_path_vivienda, tables_path)
        # --- ANALYSIS 6: ¿CUÁL ES EL VALOR ACTUAL DE LAS PROPIEDADES EN ALQUILER? ---
        valor_actual_propiedad_alquiler(eff_data, output_path_vivienda, tables_path)

    if (
        run_activos_analysis
    ):  # if defined True at the beginning of main(), all these analyses will run
        ####################################
        # ANÁLISIS MÓDULOS DE ACTIVOS
        ####################################
        # --- ANALYSIS 1: Distribución de los activos de los hogares españoles ---
        activos_hogares(eff_data, output_path_activos, tables_path)

    # --- Generate and save the final report ---
    generate_report(
        eff_year, output_path, "template_pensiones.yaml", "informe_pensiones"
    )
    generate_report(
        eff_year, output_path_vivienda, "template_vivienda.yaml", "informe_vivienda"
    )


# --------------------------
# Entry point of the script
# --------------------------
if __name__ == "__main__":
    main()
```

5. **analisis_1.py**

```
from pathlib import Path
import pandas as pd
from tesorotools.database.local import ShortcutDatabase
from tesorotools.utils import format_table
from tesorotools.artists.barh_plot import _plot_barh_chart, Column
import matplotlib.pyplot as plt

# Constants
TIPOLOGIA_COL: str = "REGVI"
FACTOR_COL: str = "FACTOR"

# Map of housing typologies
TIPOLOGIA_ALIAS = {
    1: "Propia por herencia o donación",
    2: "Propia, por compra, totalmente pagada",
    3: "Propia, por compra, con pagos pendientes (hipotecas)",
    4: "Alquilada",
    5: "Cedida gratis o a bajo precio (por otro hogar, pagada por la empresa…)",
    6: "Otra forma",
}


def viviendas_tipologia(
    ecepov_db: ShortcutDatabase,
    ecepov_year: int,
    data: pd.DataFrame,
    local_path: Path,
) -> pd.DataFrame:
    # ----- Raw counts (Observaciones) -----
    raw_counts: pd.Series = data.groupby(TIPOLOGIA_COL).size()
    raw_counts.name = "Observaciones"
    raw_counts = raw_counts.rename(TIPOLOGIA_ALIAS).copy()
    raw_counts["Total"] = raw_counts.sum()

    # ----- Weighted counts (Viviendas) -----
    weighted: pd.Series = data.groupby(TIPOLOGIA_COL)[FACTOR_COL].sum()
    weighted.name = "Viviendas"
    weighted = weighted.rename(TIPOLOGIA_ALIAS).copy()
    weighted_total = weighted.sum()
    weighted["Total"] = weighted_total
    weighted_pct: pd.Series = weighted / weighted_total * 100
    weighted_pct.name = "Viviendas (%)"

    # ----- Create Summary Table -----
    summary: pd.DataFrame = pd.concat([raw_counts, weighted, weighted_pct], axis=1)
    summary.index.name = "Regimen de Tenencia"

    ################################################
    # ----- Save to Excel -----
    output_path: Path = ecepov_db.get_products_path(year=ecepov_year) / "viviendas"
    output_path.mkdir(parents=True, exist_ok=True)
    output_file: Path = output_path / "ecepov_2021.xlsx"

    with pd.ExcelWriter(output_file, engine="openpyxl") as writer:
        summary.to_excel(writer, sheet_name="reg tenencia vivienda")
    print(f"Excel file saved to: {output_file}")

    ################################################
    # ----- Save formatted table to local 'tables' folder -----
    table = format_table(
        summary,
        format_dict={
            "Observaciones": {"decimals": 0, "units": ""},
            "Viviendas": {"decimals": 0, "units": ""},
            "Viviendas (%)": {"decimals": 1, "units": "%"},
        },
    )
    local_path.mkdir(parents=True, exist_ok=True)
    table_path = local_path / "table1.feather"
    table.to_feather(table_path)
    print(f"Formatted table saved to: {table_path}")

    ################################################
    # Create the output file
    images_dir = table_path.parent.parent / "images"  # one level up, then images
    images_path = images_dir / "image1.png"

    # Extract the last column ("Viviendas (%)") for the relevant rows
    plot_data = summary.loc[
        "Propia por herencia o donación":"Otra forma", [summary.columns[-1]]
    ]

    # Clean the percent strings and convert to float
    plot_data_cleaned = (
        plot_data[summary.columns[-1]]
        .str.replace("%", "", regex=False)
        .str.replace(",", ".", regex=False)
        .astype(float)
    )

    plot_data_cleaned.name = Column.VALUE.value

    # Remove index name (e.g., "Regimen de Tenencia")
    plot_data_cleaned.index.name = None

    # Create required dicts
    standard_dict = {
        Column.AXIS: None,
        Column.VALUE: plot_data_cleaned,
    }

    alias = {label: label for label in plot_data_cleaned.index}

    # Plot
    _plot_barh_chart(
        images_path,
        standard_dict=standard_dict,
        alias=alias,
        sorted=True,
        format={"decimals": 1, "units": "%"},
        annot_format={"decimals": 1, "units": "%"},
    )

    print(f"Bar chart saved to: {images_path}")

    return summary
```

7. **data_loader.py**

```
import pandas as pd
from tesorotools.database.local import ShortcutDatabase


def load_ecepov_adultos(ecepov_db: ShortcutDatabase, ecepov_year: int):
    return pd.read_feather(
        ecepov_db.get_processed_path(ecepov_year)
        / f"ECEPOVadultos_{ecepov_year}.feather"
    )


def load_ecepov_hogar(ecepov_db: ShortcutDatabase, ecepov_year: int):
    return pd.read_feather(
        ecepov_db.get_processed_path(ecepov_year) / f"ECEPOVhogar_{ecepov_year}.feather"
    )


def load_ecepov_vivienda(ecepov_db: ShortcutDatabase, ecepov_year: int):
    return pd.read_feather(
        ecepov_db.get_processed_path(ecepov_year)
        / f"ECEPOVvivienda_{ecepov_year}.feather"
    )

```

### Crear la estructura de nuesto proyecto en la carpeta compartida

Existe un problema relacionado con la manera de acceder a la carpeta compartida desde Python, ya que los usuarios cambian y, por lo tanto, cada usuario no puede usar una única dirección de acceso a la carpeta compartida. Para resolver este problema, la estructura del proyecto se amolda a ciertas funciones de acceso a carpetas de `tesorotools-python` que permiten vía un acceso directo guardado en nuestro local (en la carpeta `data`), podemos acceder a la carpeta compartida, donde se guardan las bases de datos a utilizar. Esto es lo que se verá primeramente en la siguiente sección.

#### Acceder a la carpeta compartida mediante los comandos de `tesorotools-python`

Dentro de la carpeta `data` se guarda el acceso directo a la carpeta concreta del proyecto. Los comandos de tesorotools permiten acceder a los archivos a través de un acceso directo, independientemente del usuario.

├── data

│   ├── proyecto_1.lnk

Este acceso directo funcionará siempre y cuando la carpeta del proyecto dentro de la carpeta compartida siga la estructura que se mostrará más abajo en la sección donde se comenta este tema.

`tesorotools.python` utiliza las siguientes funcionalidad que permiten acceder a las carpetas dentro de la carpeta compartida a partir del acceso directo en nuestro local. El script `local.py` de `tesorotools-python` (ver abajo) contiene las diferentes funcionalidades que permiten acceder a las carpetas específicas desde la carpeta del proyecto dentro de la carpeta compartida. Además, los análisis realizados también pueden guardarse dentro de la carpeta compartida utilizando estas funcionalidades:

```
"""
Este módulo trata de recoger todas las comunalidades de las bases de datos locales que tenemos en OneDrive, para estandarizar el trabajo con ellas y evitarnos dolores de cabeza en el futuro.
"""

from pathlib import Path

from tesorotools.utils import SYSTEM
from tesorotools.utils.shortcuts import resolve_shortcut


class LocalDatabase:
    """
    Todas las bases de datos locales que tenemos deben ser una instancia de esta, ya sea directamente o a través de una subclase
    """

    def __init__(self, root_path: Path):
        self.root_path: Path = root_path

    def get_year_path(self, year: int) -> Path:
        return self.root_path / str(year)

    def get_raw_path(self, year: int) -> Path:
        return self.get_year_path(year) / "raw"

    def get_processed_path(self, year: int) -> Path:
        processed_path: Path = self.get_year_path(year) / "processed"
        processed_path.mkdir(parents=True, exist_ok=True)
        return processed_path

    def get_products_path(self, year: int) -> Path:
        products_path: Path = self.get_year_path(year) / "products"
        products_path.mkdir(parents=True, exist_ok=True)
        return products_path


class ShortcutDatabase(LocalDatabase):
    """Base de datos local cuya ruta viene data a través de un acceso directo (Windows) o enlace simbólico (Linux)"""

    def __init__(self, root_path: Path, shortcut: str):
        db_path = (
            root_path / f"{shortcut}.lnk"
            if SYSTEM == "Windows"
            else root_path / shortcut
        )
        db_resolved_path: Path = resolve_shortcut(db_path)
        super().__init__(root_path=db_resolved_path)
```

### Estructura del proyecto en la carpeta compartida

Por lo general, nuestro proyecto debera tener la estructura siguiente. Supongamos que el nombre del proyecto es `ECEPOV`, dentro de esta carpeta estarán las distintas carpetas para cada uno de los años para los cuales se tengan datos de por ejemplo la encuesta. Dentro de cada uno de los años, tendremos cuatro carpetas diferentes:

* La carpeta `doc` donde se encontrarán los documentos relevantes para el proyecto (manuales de uso, cuestionarios, variables de interés, etc.)
* La carpeta `processed` contendrá los datos procesados, es decir extraídos del formato original (`.txt`, `.csv`, etc.) a formato `.feather`, más pequeño y fácil de utilizar.
* La carpeta `products` contiene el resultado de los análisis que se lleven a cabo, dentro de esta carpeta puede haber varias subcarpetas para cada uno de los distintos módulos o bloques de análisis que se lleven a cabo, y puede haber también una carpeta `data_creation` para todos aquellos archivos de datos de interés creados durante el análisis
* La carpeta `raw` contiene las bases de datos en su formato original

ECEPOV/
└── 2021/
    ├── doc/
    │   ├── cuestionario_ECEPOV.pdf
    │   ├── dr_ECEPOVadultos_2021.xlsx
    │   ├── dr_ECEPOVhogar_2021.xlsx
    │   └── dr_ECEPOVvivienda_2021.xlsx
    ├── processed/
    │   ├── ECEPOVadultos_2021.feather
    │   ├── ECEPOVhogar_2021.feather
    │   └── ECEPOVvivienda_2021.feather
    ├── products/
    │   ├── viviendas/
    │   │   └── ecepov_2021.xlsx
    │   ├── data_creation
    │   │   └── data_file_1.feather
    │   │   └── data_file_2.feather
    │   └── planes_pensiones_2021.docx
    ├── raw/
    │   ├── ECEPOVadultos
    │   ├── ECEPOVhogar
    │   ├── ECEPOVvivienda
    │   └── LeemeECEPOV_2021.txt

## Crear un nuevo proyecto en Github

Ahora mismo hemos creado nuestro proyecto en local y tenemos también el proyecto creado en la carpeta compartida. A pesar de ello, el grueso de los archivos del análisis están en nuestro local ya que en la carpeta compartida solo están las bases de datos (originales y procesadas) y los resultados que surjan del análisis. Para que todos podamos acceder al proyecto, modificarlo, ampliarlo y mejorarlo, es necesario tener una plataforma que nos permita hacer precisamente esto, y es aquí donde entra Github.

En Github podemos tanto subir nuestro proyecto para que otro puedan descargarlo y hacer modificaciones al mismo como descargarnos nosotros un proyecto que haya creado otra persona. Para subir el proyecto y las distintas modificaciones a Github es primero de todo necesario crear un nuevo repositorio en Github.

### Crear una cuenta en Github

XXXXXXXXXXXXX

### Cual es la diferencia entre Git y Github?

XXXXXXXXXXXXXX

### Crear un nuevo repositorio para el proyecto en Github

Un repositorio en Github es el equivalente a un nuevo proyecto, donde se almacenarán los archivos y modificaciones que se lleven a cabo en el proyecto por todos los miembros que tengan acceso al mismo.

Para crear un repositorio es necesario entrar en Github y clickar sobre `Create new repository`. Rellenar los datos del proyecto, incluyendo el nombre del proyecto: la visibilidad puede ser privada (solo para los invitados) o pública (que pueda verlo cualquier persona); no es necesario crear un archivo `.gitignore` (si ya lo tenemos creado en el proyecto en nuestro local que subiremos); no es necesaria una licencia. Una vez completados todos los campos, crear el repositorio.

### Subir el proyecto desde nuestro local al repositorio de Github en la nube

El proyecto que tenemos en local queremos que quede asociado al repositorio creado en Github, para que cualquier cambio o hagamos en local podamos subirlo al repositorio para el acceso de todos aquellos que queramos que participen en el proyecto.

Esta asociación se hace a través de la terminal de Visual Studio Code. Aquí abrimos la carpeta del proyecto de nuestro local y en la terminal escribimos los siguientes comandos:

* Incializamos un nuevo repositorio de git en nuestro local (si no había sido inicializado previamente): `git init`
* Asociamos el repositorio en Github con nuestro proyecto en local: `git remote add origin https://github.com/CrMiRu/vivienda_ecepov.git`
* Añadimos todos los archivos y carpetas a subir al repositorio de Github (a excepción de aquellos que estén en el archivo `.gitignore`): `git add .`
* Hacemos el primer "commit" (un registro de cambios realizados en el código o archivos de un proyecto): `git commit -m "Initial"`
* Subimos nuestro proyecto del local al repositorio en Github (en la nube): `git push origin master` (la rama que subimos es la "master" que suele ser la principal por definición; si hemos creado otras ramas y estamos trabajando sobre ellas, podemos subirlas también)

Una vez hemos subido el proyecto a Github, podemos ir ahí a `settings`, luego a `collaborators` e invitar a todas aquellas personas que queremos que tengan acceso al repositorio (e.g., `sgtyfianalisisfinanciero`).

### Descargar (clonar) un repositorio (proyecto) existente en Github en nuestro local

Si no somos nosotros los que estamos creando el proyecto y subiéndolo a Github, sino que es otra persona la que lo ha creado en su local y luego lo ha subido a Github, y queremos descargárnoslo (clonarlo) para tenerlo en nuestro local, trabajar con él, modificarlo y subir los cambios a Github para que lo vea el resto del equipo, entonces tenemos que hacer lo siguiente:

* Entrar en Github y seleccionar el repositorio que queremos clonar. Copiar la URL del proyecto `<> Code`
* Ir al lugar dentro de nuestro local donde queremos que se cree la carpeta del proyecto (por ejemplo: en el `escritorio`, en `documentos`, etc.) y abrir esta dirección con Visual Studio Code. En la terminal escribimos el siguiente comando para clonar el repositorio (proyecto) de Github en nuestro local: `git clone https://github.com/sgtyfianalisisfinanciero/planes_pensiones.git` Nuestro proyecto se acaba de crear como una nueva carpeta en la dirección del local donde estábamos
* Abrimos esta nueva carpeta del nuevo proyecto en Visual Studio Code y en la terminal sincronizamos el proyecto (sus paquetes y componentes): `uv sync`
* En la esquina inferior derecha escogemos el entorno virtual correcto `.venv` para trabajar con el proyecto
* Añadimos este `.venv` dentro del archivo `.gitignore` para que no tengamos en cuenta la gran cantidad de archivos que se crean aquí al subir nuestros cambios a Github. Ahora el proyecto está listo para que podamos empezar a trabajar con él en nuestro local y podamos subir cualquier modificación y mejora a Github para acceso de todos.

### Los comandos más importantes de Github

La idea de trabajar con Github es poder mantener un histórico de los cambios que se van produciendo, centralizados en una misma localización y que los distintos miembros que trabajan en un proyecto puedan acceder e interactuar con el proyecto en paralelo. Para ello, es necesario conocer algunos comandos de Github importantes:

**Crear una nueva rama (branch).** Para trabajar en nuevas funcionalidades sin modificar directamente la rama principal (`main` o `master`): `git checkout -b nombre-nueva-rama`
En Visual Studio Code, puedes ver en la esquina inferior izquierda en qué rama estás trabajando.

**Guardar los cambios en la rama**. Primero, puedes revisar qué archivos han cambiado con: `git status`
Luego, añade todos los archivos modificados al "staging area": `git add .`
O solo un archivo específico: `git add archivo.py`
Después, crea un *commit* con un mensaje explicativo: `git commit -m "Descripción de los cambios"`

**Subir los cambios a GitHub**. Para enviar tus cambios a la rama remota correspondiente en GitHub: `git push origin nombre-de-la-rama`

**Cambiar de rama**. Si quieres cambiar a otra rama existente: `git checkout nombre-de-la-rama`
O en versiones recientes de Git, puedes usar también: `git switch nombre-de-la-rama`

**Ver todas las ramas del proyecto**. Para listar las ramas locales: `git branch`
Para ver ramas remotas también: `git branch -a`

**Fusionar ramas (merge)**. Antes de fusionar, asegúrate de estar en la rama a la que quieres traer los cambios (por ejemplo, `master` o `main`): `git checkout master`
Luego actualiza la información de las ramas remotas: `git fetch origin`
Y realiza el *merge* de la rama que deseas unir: `git merge nombre-de-la-rama`
Finalmente, sube los cambios a GitHub: `git push origin master`
Asegúrate de revisar y resolver cualquier conflicto que pueda aparecer durante el `merge`.

**Descargar y sincronizar cambios desde GitHub**. Para obtener actualizaciones de las ramas remotas: `git fetch origin`
Crear una nueva rama local a partir de una rama remota: `git checkout -b nombre-local origin/nombre-remoto`
Si estás trabajando en un proyecto Python y usas `uv`: 

```
uv sync
uv pip install -e .
```

**Actualizar tu rama local con los últimos cambios de `main` o `master`**. Esto es útil para mantener tu rama actualizada antes de hacer `merge` o abrir un Pull Request:

```
git checkout tu-rama
git fetch origin
git merge origin/main
```

**Eliminar una rama local**: `git branch -d nombre-de-la-rama`
Si ya la subiste a GitHub y también quieres eliminarla remotamente: `git push origin --delete nombre-de-la-rama`

**Ver historial de cambios (commits)**: `git log`

Descargar una actualización de uno de los proyectos que se encuentren en Github:

```
git fetch origin
git checkout -b revision origin / revision #create a local branch called “revision” tracking the remote one
uv sync
uv pip install -e .
git switch master
git merge revision
git push origin master
```
## Trabajar en proyectos desde el escritorio virtual

### Crear un entorno virtual (.venv) en el disco C: del escritorio virtual

Cuando trabajamos en un **escritorio virtual** con una carpeta compartida (por ejemplo, una unidad de red o sincronizada), es recomendable **crear el entorno virtual en el disco local (C:)** en lugar de dentro de la carpeta del proyecto.

Esto evita:

- Sobrecargar la carpeta compartida con dependencias.
- Problemas de sincronización.
- Lentitud en el acceso a archivos.
- Conflictos de permisos.

Para ello utilizamos `uv`, una herramienta moderna para gestionar proyectos y dependencias en Python.

### Inicializar el proyecto

```bash
uv init
```

Este comando:
- Crea la estructura básica del proyecto.
- Genera el archivo pyproject.toml.
- Permite que uv gestione las dependencias del proyecto.

Debe ejecutarse dentro de la carpeta del proyecto.

### Crear el entorno virtual en C:\venvs
```bash
uv venv C:\venvs\prueba_cristobal
```
Este comando:
- Crea un entorno virtual independiente.
- Lo guarda en `C:\venvs\prueba_cristobal`
- Evita que el entorno se cree dentro de la carpeta compartida.

Puedes cambiar `prueba_cristobal` por el nombre que desees para tu entorno.

### Activar el entorno virtual

En PowerShell: `C:\venvs\prueba_cristobal\Scripts\Activate.ps1`

Al activarlo:
- La terminal comienza a usar el Python de ese entorno.
- Los paquetes que instales se guardarán dentro de ese entorno.
- Verás el nombre del entorno al inicio de la línea de comandos.

### Instalar paquetes en el entorno activo

`uv add matplotlib --active`

Este comando:
- Instala el paquete matplotlib.
- Lo añade automáticamente a las dependencias del proyecto (`pyproject.toml`).
- Usa el entorno virtual que está activo gracias a `--active`.

### Eliminar el entorno virtual

Si necesitas eliminar el entorno:

`Remove-Item -Recurse -Force C:\venvs\prueba_cristobal`

Esto borrará completamente el entorno virtual sin afectar al proyecto.