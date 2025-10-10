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
### *VS Code*
### *Python*
## Librerías externas
### Entornos virtuales
## Control de versiones
### En solitario
### Con colaboradores
## Análisis de datos
### Problemas comunes
### *tesorotools*
## Estructura estándar
