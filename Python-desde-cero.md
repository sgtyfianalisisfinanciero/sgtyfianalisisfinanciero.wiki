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
## Estructura estándar
