# Visualizador de Series — Descripción y Flujo de Ejecución

Introducción: ¿Qué es Streamlit y cómo crea la web esta aplicación?
------------------------------------------------------------------------

Streamlit es un framework ligero para crear aplicaciones web interactivas con Python.
Funciona de forma declarativa y orientada a widgets: el desarrollador escribe un
script que define la interfaz (entradas, botones, gráficas) y Streamlit ejecuta
ese script para generar la página. Características clave:

- Ejecución por eventos y reruns: cada interacción del usuario (clic, selección,
  entrada de texto) provoca que Streamlit re-ejecute el script completo desde el
  inicio. Esto simplifica el modelo mental (no hay que programar un servidor web
  tradicional), pero requiere manejar el estado explícitamente.
- `st.session_state`: contenedor persistente entre reruns. Valores como las
  series seleccionadas o nombres personalizados se guardan aquí para que
  sobrevivan a las re-ejecuciones.
- Widgets declarativos: funciones como `st.selectbox`, `st.multiselect` o
  `st.date_input` definen controles que Streamlit renderiza y gestiona.
- En Streamlit, los componentes UI ("user interface components") se crean a través
  de funciones `st.*`
  ```
  st.title("My App")          # Title text
  st.write("Hello")           # Text
  st.button("Click me")       # Button
  st.slider("Age", 0, 100)    # Slider
  st.text_input("Name")       # Text input
  st.checkbox("I agree")      # Checkbox
  st.line_chart(data)         # Chart
  ```

Cómo esta app construye la web
-------------------------------

El flujo para levantar la interfaz en esta aplicación es:

1. `main.py` configura la página (`st.set_page_config`) y carga estilos (fonts)
   mediante `inject_cabinet_grotesk()` que inyecta CSS con las fuentes.
2. `main.py` llama a `show_ui()` en `ui.py`.
3. `ui.show_ui()` define la estructura de la página usando widgets y layout:
   - Divide la vista en dos columnas (izquierda: selección/búsqueda; derecha: gráfico/tablas).
   - Crea widgets (selectboxes, multiselects, sliders, botones) que el usuario
     utiliza para elegir series y opciones de visualización.
   - Lee y actualiza `st.session_state` para mantener persistencia entre reruns.
4. Cuando el usuario pulsa acciones (por ejemplo "Añadir serie" o "GENERAR"),
   Streamlit vuelve a ejecutar `show_ui()` y los widgets devuelven los valores
   actuales; el código utiliza esos valores (desde `st.session_state` y los
   retornos de los widgets) para decidir qué mostrar.
5. Para obtener datos y gráficos la UI delega a módulos de servicio:
   - `series_server.get_series` / `get_hierarchy` para recuperar datos y jerarquías.
   - `grafico_server.plot_selected_series` para construir la figura Plotly.

La combinación de reruns + `st.session_state` hace que la lógica sea sencilla
de seguir: cada render lee el estado (widgets + session_state), calcula lo
necesario (llamadas a servicios, transformación de datos) y declara qué
componentes visualizar. No hay bucles de escucha ni endpoints HTTP explícitos.

```
main.py
 └─ app bootstrap (styling, config)

ui.py
 ├─ user input
 ├─ layout
 ├─ session_state ownership
 └─ orchestration

series_server.py
 ├─ facade
 ├─ session_state compatibility
 ├─ business logic
 └─ hides SQL

grafico_server.py
 ├─ visualization logic
 └─ Plotly only

data_sql.py
 ├─ database
 ├─ SQL
 └─ normalization
```

### series_server.py — Funciones y flujo de ejecución

Este módulo actúa como capa intermedia entre la UI (`ui.py`) y la persistencia
(`data_sql.py`). Su objetivo es ofrecer una API orientada a la aplicación para
obtener jerarquías, catálogos y series, además de aplicar filtros/transformaciones
mínimas antes de devolver los datos.

- Funciones clave (resumen):

  - `get_hierarchy(root_name: str) -> dict` → devuelve la jerarquía (delegando a `data_sql`).
    - Qué hace: devuelve un diccionario anidado representando categorías y hojas
      (delegando a `data_sql.get_hierarchy_dict`).
    - Para qué se usa: construir selectboxes jerárquicos en la UI y para generar
      la lista plana utilizada por la búsqueda por texto.
  - `get_series(series_codes: list[str], start_date=None, end_date=None, dimensions=None) -> pd.DataFrame` → orquesta la llamada a
    `data_sql.get_series`, valida parámetros y puede cachear o adaptar resultados.
    - Qué hace: coordina la obtención de datos desde `data_sql.get_series`, aplica
      validaciones de parámetros y puede normalizar/filtrar columnas adicionales.
    - Para qué se usa: recuperar las series solicitadas por el usuario antes de
      graficarlas o mostrarlas en tablas.
- Flujo típico:

  1. `ui.py` solicita datos a `series_server` (por ejemplo `get_series`).
  2. `series_server` valida parámetros y llama a `data_sql`.
  3. `data_sql` ejecuta consultas y devuelve DataFrames normalizados.
  4. `series_server` puede aplicar pasos adicionales (metadatos, cache) y devuelve al UI.

### grafico_server.py — Funciones y flujo de ejecución

Este módulo encapsula la lógica de creación de gráficos (Plotly). Recibe
series y opciones de formateo y retorna una `Figure` lista para mostrar en
la UI, y opcionalmente los datos transformados.

- Funciones clave (resumen):

  - `plot_selected_series(selected_series, date_range, ..., return_data=False)`:
    construye la figura y, si `return_data=True`, devuelve también un DataFrame largo
    (`fecha`, `_serie`, `valores`) utilizado por la UI para pivote y exportación.

    - Qué hace: transforma los datos según los parámetros (base100/porcentajes),
      genera trazas para cada serie, aplica estilos y prepara anotaciones.
    - Para qué se usa: generar la `Figure` que se muestra en la UI y, si se pide,
      devolver el DataFrame "exacto" usado para la gráfica para descarga.
  - Helpers conceptuales que pueden existir dentro del módulo:

    - `_apply_base_100(df)` — normaliza series para base 100.
    - `_to_percentage(df)` — convierte valores absolutos a cambios porcentuales.
    - `_build_trace(code, series_data, style)` — crea una traza Plotly por serie.
- Flujo típico:

  1. `ui.py` llama a `plot_selected_series(...)` con las series y opciones.
  2. `grafico_server` aplica transformaciones numéricas (base100, %), formatea
     valores y construye la figura Plotly con trazas y estilos.
  3. Devuelve la figura y, si procede, los datos en formato largo.

### Extracción de datos desde `data_sql.py`

`data_sql.py` es el módulo que encapsula la interacción con la base de datos. Sus
responsabilidades y comportamiento principal son:

- Conexión y configuración:

  - Lee los parámetros de conexión en `config/database.yaml` mediante `read_config()`.
  - Construye la cadena de conexión con `get_connection_string()` y expone un
    engine SQLAlchemy singleton a través de `_get_engine()` para reutilizar conexiones.
- Funciones principales:

  - `get_catalog()` → intenta leer una tabla `series_catalog` (si existe) y, en caso
    contrario, deriva el catálogo con una consulta a `measurements`.
  - `get_series(series_names, start_date=None, end_date=None, dimensions=None)` →
    ejecuta una consulta SQL por cada serie en `series_names` sobre la tabla `measurements`.
    - Filtra por rango de fechas (`date BETWEEN :start_date AND :end_date`).
    - Si `dimensions` se pasa, aplica un filtro JSONB `dimensions @> CAST(:dimensions AS JSONB)`.
    - Para cada serie devuelve un DataFrame con columnas renombradas a `fecha` y `valores`.
    - Siempre intenta eliminar información de zona horaria con `.dt.tz_localize(None)`.
    - Retorna:
      - Si se solicitó una sola serie: un DataFrame con columnas `['fecha', 'valores', 'series_name']`.
      - Si se solicitaron varias: concatena por fecha y devuelve un DataFrame ancho con
        `fecha` + una columna por código de serie.
  - `get_hierarchy_dict(root_name='diario')` → construye y cachea (con `lru_cache`) un
    diccionario anidado que representa la jerarquía (tablas `hierarchy` y `metrics`):
    las hojas son pares `{codigo_serie: nombre_amigable}` para que `ui.py` pueda navegar
    o aplanar la estructura.
  - `upload_series(...)` → helper para insertar/actualizar métricas y valores desde
    estructuras tipo YAML (uso para carga masiva/ingesta).
- Tablas y columnas usadas (según implementación):

  - `measurements`: columnas mínimas `date`, `value`, `name`, `dimensions` (JSONB).
  - `hierarchy`: columnas mínimas `id`, `name`, `parent_id`.
  - `metrics`: columnas mínimas `id`, `name`, `dimensions`, `hierarchy_id`.
  - `series_catalog` (opcional): `nombre`, `descripcion`.
- Consideraciones operativas:

  - La eliminación de timezone (`tz_localize(None)`) ocurre en `get_series` para
    garantizar datetimes tz-naive antes de procesar/serializar los datos.
  - `get_hierarchy_dict` está cacheada; si la jerarquía cambia en la BD, hay que
    reiniciar la app o invalidar la caché para ver cambios.
  - El filtrado por `dimensions` utiliza operaciones JSONB de Postgres (`@>`),
    por lo que la base de datos debe soportar consultas JSONB para esa funcionalidad.

Ejemplo: qué devuelve `get_series(["ABC"] , start_date="2020-01-01")`

- Un DataFrame con columnas `fecha` (datetime sin tz), `valores` (numérico),
  `series_name` ("ABC"). Este formato es precisamente el que `_load_series_dataframe`
  en `ui.py` normaliza (renombrando `valores` a la columna con el código si es necesario).

Diagrama de secuencia (PlantUML)
--------------------------------

El siguiente diagrama de secuencia describe el flujo completo desde la
interacción del usuario hasta la ejecución de consultas y la construcción del gráfico.

```plantuml
@startuml
actor Browser as User
participant "Streamlit\nRuntime" as Streamlit
participant "main.py" as Main
participant "ui.py" as UI
participant "series_server.py" as Series
participant "grafico_server.py" as Graf
participant "data_sql.py" as DataSQL
database "Database" as DB

User -> Streamlit: Interactúa (click, select, input)
activate Streamlit
Streamlit -> Main: Ejecuta script (rerun)
activate Main
Main -> Main: st.set_page_config(), inject fonts
Main -> UI: show_ui()
activate UI

alt Navegación / selección
  UI -> Series: get_hierarchy(root)
  activate Series
  Series -> DataSQL: construir/ejecutar consulta jerarquía
  activate DataSQL
  DataSQL -> DB: SELECT desde hierarchy/metrics
  DB --> DataSQL: filas
  DataSQL --> Series: DataFrame jerarquía
  deactivate DataSQL
  Series --> UI: diccionario jerárquico
  deactivate Series
end

alt Carga de series
  UI -> Series: get_series(codes, start_date, end_date, dimensions)
  activate Series
  Series -> DataSQL: ejecutar query por cada serie (measurements)
  activate DataSQL
  DataSQL -> DB: SELECT date,value FROM measurements ...
  DB --> DataSQL: filas
  DataSQL --> Series: DataFrame(s) (fecha,valores,...)
  deactivate DataSQL
  Series --> UI: DataFrame (ancho o single-series)
  deactivate Series
end

UI -> Graf: plot_selected_series(params, return_data=True)
activate Graf
Graf -> Series: (opcional) pedir series si no recibidas
Graf -> Graf: transformar datos (base100, %), construir Plotly Figure
Graf --> UI: Figura Plotly + df_plotdata (largo)
deactivate Graf

UI -> Streamlit: st.plotly_chart(fig), st.dataframe(...), st.download_button(...)
Streamlit --> User: Renderiza la página actualizada
deactivate UI
deactivate Main
deactivate Streamlit
@enduml
```

## Diagramas de flujo - Funcionamiento del programa

### Big-picture architecture & control flow

```
┌────────────┐
│  Browser   │
│ (User)     │
└─────┬──────┘
      │ HTTP request
      ▼
┌───────────────────────────┐
│        main.py             │
│  - set_page_config         │
│  - inject fonts            │
│  - call show_ui()          │
└─────────┬─────────────────┘
          ▼
┌───────────────────────────┐
│         ui.py              │
│  show_ui()                 │
│                           │
│  owns interaction logic   │
│  reads/writes session     │
└─────────┬─────────────────┘
          │ calls
          ▼
┌───────────────────────────┐
│     series_server.py       │
│  facade / service layer   │
│                           │
│  - get_series()            │
│  - get_hierarchy()         │
│  - session_state sync      │
└─────────┬─────────────────┘
          │ SQL helpers
          ▼
┌───────────────────────────┐
│        data_sql.py         │
│  SQLAlchemy + SQL          │
│                           │
│  - get_series              │
│  - get_hierarchy_dict      │
└─────────┬─────────────────┘
          ▼
┌───────────────────────────┐
│         Database           │
│  measurements / hierarchy │
└───────────────────────────┘

```

### Full sequence diagram (open app → select series → see chart)

```
User
 │
 │ Open URL
 ▼
Streamlit runtime
 │
 │ Run main.py (top → bottom)
 ▼
main.py
 │  set_page_config()
 │  inject fonts
 │  call show_ui()
 ▼
ui.py : show_ui()
 │
 │ _init_state()
 │ ├─ selected_series = []
 │ ├─ custom_names = {}
 │ └─ generated_once = False
 │
 │ import get_series, get_hierarchy
 ▼
series_server.py (import-time)
 │
 │ initialize st.session_state keys (compat)
 │
 ▼
ui.py (LEFT PANEL)
 │
 │ root selection
 │
 │ call get_hierarchy(root)
 ▼
series_server.get_hierarchy()
 │
 │ call data_sql.get_hierarchy_dict()
 ▼
data_sql.py
 │
 │ SQL queries (hierarchy + metrics)
 │
 ▼
Return nested dict
 │
 ▼
ui.py
 │
 │ show selectboxes
 │
 │ user clicks:
 │ │  "Añadir serie" → CODE = "ES10YT=RR"
 │ ▼
 │ st.session_state["selected_series"].append("ES10YT=RR")
 │ st.session_state["custom_names"]["ES10YT=RR"] = "España"
 │
 │ (Streamlit reruns everything)
 ▼
ui.py (RIGHT PANEL)
 │
 │ codes = ["ES10YT=RR"]
 │
 │ call _load_series_dataframe(codes)
 ▼
series_server.get_series()
 │
 │ call data_sql.get_series(["ES10YT=RR"])
 ▼
data_sql.get_series()
 │
 │ SQL SELECT measurements
 │
 ▼
Return DataFrame
 │
 ▼
ui.py
 │
 │ call plot_selected_series(...)
 ▼
grafico_server.py
 │
 │ for each series:
 │ │  get_series(["ES10YT=RR"])
 │ │  normalize / filter / base100
 │ │  add Plotly trace
 │
 ▼
Return fig, df_plotdata
 │
 ▼
ui.py
 │
 │ render chart
 │ │
 │ │ render table
 │ │
 │ │ offer Excel download
 ▼
User sees chart 📈

```

## ¿Porqué utilizamos un servidor al cual nos conectamos para ejecutar este programa y acceder a la base de datos vía SQL?

### ¿Por qué es útil utilizar un servidor externo?

Aunque podríamos ejecutar los programas y acceder a la base de datos desde cada ordenador personal, hay varias razones por las que utilizar un **servidor externo** es más efectivo:

1. **Disponibilidad 24/7:** Un servidor puede estar encendido todo el tiempo, ejecutando aplicaciones o procesos sin depender de nuestro ordenador.
2. **Acceso remoto:** Puedes conectarte desde cualquier lugar y compartir recursos con otros usuarios.
3. **Mayor potencia:** Los servidores suelen tener a veces más memoria, CPU o almacenamiento que un ordenador personal.
4. **Seguridad y backups:** Los datos se pueden centralizar, hacer copias de seguridad automáticas y controlar permisos.
5. **Escalabilidad:** Si tu proyecto crece (por ejemplo, muchas consultas a la base de datos), un servidor puede ampliarse para soportarlo.

### ¿Cuál es la estructura general de un servidor?

Un servidor típico que aloja aplicaciones, Python y bases de datos suele tener varias capas:

```
[Usuario/Cliente] <--internet--> [Servidor]
                                   ├─ Sistema operativo (Linux suele ser el más común)
                                   ├─ Servidor web (Nginx, Apache)
                                   ├─ Aplicaciones (Python, Node.js, etc.)
                                   ├─ Base de datos (MySQL, PostgreSQL)
                                   └─ Servicios de seguridad y gestión (SSH, firewalls)

```

* **Sistema operativo:** Controla el hardware y permite ejecutar programas.
* **Servidor web (Nginx, Apache):** Atiende solicitudes HTTP/HTTPS y dirige el tráfico a tu aplicación.
* **Aplicaciones:** Por ejemplo, programas en Python que hacen cálculos, procesan datos o sirven páginas web.
* **Base de datos:** Almacena información estructurada accesible mediante SQL.
* **Servicios de acceso y seguridad:** SSH, firewalls, VPN, etc.

```
[Tu ordenador / Cliente]
   ├── SSH (Puerto 22) ──────────────▶ [Servidor] 
   │                                  ┌───────────────────────────────┐
   │                                  │ Sistema Operativo (Linux)     │
   │                                  ├───────────────────────────────┤
   │                                  │ Seguridad / Firewall           │
   │                                  ├───────────────────────────────┤
   │                                  │ Nginx (Servidor Web)           │◀── HTTP/HTTPS (Puertos 80/443)
   │                                  │  ├── App Web Python 1           │
   │                                  │  ├── App Web Python 2           │
   │                                  │  └── App Node.js                │
   │                                  ├───────────────────────────────┤
   │                                  │ Base de Datos                  │
   │                                  │  ├── MySQL (Puerto 3306)       │
   │                                  │  └── PostgreSQL (Puerto 5432) │
   │                                  └───────────────────────────────┘
   │
[Navegador Web]
   └── HTTP/HTTPS (Puertos 80/443) ─▶ Nginx ──▶ Redirige a App Web correspondiente

```

### Los Puertos (puertas del servidor) como vías de entrada desde nuestro ordenador al servidor

Los servidores usan **puertos** para diferenciar servicios:

* **22:** SSH (acceso remoto seguro)
  * Podemos acceder desde **Visual Studio Code** o desde **PowerShell**
  * **Qué es:** Es un protocolo seguro para acceder a la línea de comandos de un servidor remoto
  * **Por qué se usa:** Permite ejecutar programas, transferir archivos y administrar el servidor de forma segura
  * **Cómo se usa:**`ssh usuario@direccion_del_servidor`
* **80:** HTTP (páginas web sin cifrado) --> acceso vía **NGINX**
  * Podemos acceder desde un **navegador web** (Chrome, Edge, etc.) utilizando la IP del servidor (10.32.7.60)
* **443:** HTTPS (páginas web cifradas) --> acceso vía **NGINX**
* **3306:** MySQL / MariaDB
  * Podemos acceder con programas como **MySQL Workbench**, **phpMyAdmin** (a través del navegador), **DBeaver**, **TablePlus**, **HeidiSQL**, etc.
  * **Qué es**: son bases de datos relacionales muy populares, orientadas a velocidad en operaciones de lectura y escritura simples.
* **5432:** PostgreSQL
  * Podemos acceder con el programa **PGAdmin**, o directamente con **python** (SQLAlchemy)
  * **Qué es**: es una base de datos relacional más avanzada, con soporte nativo para datos complejos, transacciones completas y funciones más sofisticadas

Los puertos son como “puertas de entrada” a servicios específicos del servidor. Para conectarse correctamente, nuestro ordenador necesita “abrir la puerta” adecuada. Esa puerta puede accederse desde distintos lugares (aplicaciones o programas) de nuestro ordenador personal.

### NGINX como el portero del servidor al que accedemos desde nuestro navegador web

**NGINX** es un **servidor web** y **proxy reverso** (= un servidor que se coloca delante de uno o varios servidores internos y actúa como intermediario para recibir solicitudes de los clientes y enviarlas al servidor adecuado). Sus funciones principales son:

1. **Servir páginas web**
   * Recibe solicitudes de los navegadores (o clientes) y entrega archivos HTML, CSS, JS, imágenes, etc.
   * Es muy eficiente y rápido, capaz de manejar miles de conexiones simultáneas.
2. **Proxy reverso y balanceo de carga**
   * Puede recibir solicitudes y enviarlas a otros servidores (por ejemplo, un servidor de aplicaciones).
   * Distribuye la carga entre varios servidores para mejorar rendimiento y disponibilidad.
3. **Gestión de seguridad y certificados**
   * Maneja HTTPS (certificados SSL/TLS) para cifrar las comunicaciones.

A **NGINX**, como servidor web, se accede principalmente desde estos **puertos estándar** :

| Puerto | Protocolo | Uso                             |
| ------ | --------- | ------------------------------- |
| 80     | HTTP      | Páginas web sin cifrado        |
| 443    | HTTPS     | Páginas web cifradas (SSL/TLS) |

Opcionalmente, NGINX puede configurarse para escuchar en **otros puertos**, pero 80 y 443 son los más comunes.

## ¿Porqué utilizamos un Dockerfile en los programas del servidor?

Un **Dockerfile** es un archivo de texto que contiene las instrucciones para crear un **contenedor**.
Es una manera de disponer de entornos aislados en las aplicaciones o programas dentro del servidor, para aislarlos
y asegurar un funcionamiento consistente a lo largo del tiempo (cada aplicación o programa puede tener
sus propias dependencias, versiones, etc.)

Básicamente un Dockerfile le dice al servidor:

* Qué sistema base usar.
* Qué programas instalar.
* Cómo configurar el entorno.
* Cómo arrancar la aplicación.

Es como una **receta** para preparar tu aplicación.

Normalmente, cada **programa / aplicación / servicio** suele tener **su propio Dockerfile.**
En nuestro servidor, todo programa se ejecutará en un contenedor aislado. Las razones son:

* Usa un lenguaje distinto (Node, Python, Java, etc.)
* Tiene dependencias distintas
* Tiene su propia forma de arrancar

Los puntos a favor de utilizar un Dockerfile son:

* **Mismo entorno en todos lados**
  Garantiza que tu aplicación funcione igual en tu PC, en el servidor y en producción.
* **Despliegue fácil y repetible**
  El servidor no se configura a mano: el Dockerfile define todo.
* **Aislamiento de aplicaciones**
  Cada programa y base de datos corre sin interferir con otros.
* **Control de versiones**
  Fija versiones exactas de sistema, lenguaje y dependencias.
* **Actualizaciones seguras**
  Puedes actualizar o volver atrás sin romper el servidor.
* **Separación entre software y datos**
  Las bases de datos mantienen sus datos aunque el contenedor se borre.
* **Recuperación rápida**
  Si el servidor falla, se reconstruye todo en minutos.
* **Configuración como código**
  El Dockerfile documenta y versiona cómo se ejecuta tu app.

### Ejemplo del Dockerfile dentro del programa de Python para crear el visualizador

#### ¿Cómo funciona?

1. **El contenedor se inicia** a partir de la imagen ligera de Python 3.13 (`python:3.13-slim`).
2. Se crea un **usuario no root** para ejecutar la aplicación de manera segura dentro del contenedor.
3. Se instalan las **librerías de PostgreSQL** (`libpq-dev`) para que la aplicación pueda conectarse a bases de datos.
4. La **herramienta `uv`** se encarga de gestionar las dependencias de Python y de ejecutar la aplicación.
5. Se copian el **código fuente** y los **archivos de configuración de Streamlit** al contenedor.
6. El **ENTRYPOINT** ejecuta `uv run streamlit run` con tu archivo principal (`src/main.py`).
7. Se **expone el puerto 8502** , lo que permite acceder a la aplicación Streamlit desde el navegador en `http://localhost:8502`.

```
FROM python:3.13-slim

ARG USERNAME
ARG USER_UID
ARG USER_GID

WORKDIR /series_ui

EXPOSE 8502

# create the nonroot user
RUN groupadd --gid $USER_GID $USERNAME \
    && useradd --uid $USER_UID --gid $USER_GID -m $USERNAME

# install pgsql driver
RUN apt-get update
RUN apt-get install libpq-dev -y


# install uv
COPY --from=docker.io/astral/uv:latest /uv /uvx /bin/  

# copy and install requirements first as dependencies change far less often than the source code
COPY .python-version .python-version
COPY pyproject.toml pyproject.toml
#COPY uv.lock uv.lock
RUN uv sync
# RUN pip install --no-cache-dir -r requirements.txt

COPY src src

# chown once the workdir is full to avoid permission errors
RUN chown -R $USER_UID:$USER_UID . 
RUN mkdir .streamlit
COPY config.toml .streamlit/config.toml
COPY credentials.toml .streamlit/credentials.toml

ENTRYPOINT [ "uv", "run", "streamlit", "run" ]

# just keep the container alive
CMD [ "src/main.py" ]
#CMD [ "sleep", "infinity" ]
```

#### Flujo explicado:

1. **SSH** :

* Te permite abrir la terminal dentro del contenedor.
* Puedes ejecutar scripts, instalar paquetes o administrar la app directamente.

2. **Navegador Web** :

* Accedes a la app de Streamlit por `http://localhost:8502`.
* El contenedor recibe la solicitud y `uv` ejecuta `streamlit run src/main.py`. En este momento empieza a ejecutarse el código de python que permite ver la aplicación web vía streamlit.

3. **Dentro del contenedor** :

* Python y sus dependencias ya están instaladas mediante `uv sync`.
* Las librerías de PostgreSQL permiten que la app se conecte a bases de datos si es necesario.
* El código fuente y la configuración de Streamlit están listos para ejecutar la app.

```
[Tu ordenador / Cliente]
   ├── SSH (Puerto 22) ───────────────▶ [Contenedor Docker]
   │                                     ┌─────────────────────────────┐
   │                                     │       Contenedor Docker      │
   │                                     │  (Imagen: python:3.13-slim) │
   │                                     ├─────────────────────────────┤
   │                                     │ Directorio de trabajo:       │
   │                                     │ /series_ui                   │
   │                                     ├─────────────────────────────┤
   │                                     │ Usuario no root creado       │
   │                                     │ (USERNAME, UID, GID)        │
   │                                     ├─────────────────────────────┤
   │                                     │ Librerías PostgreSQL         │
   │                                     │ (libpq-dev)                  │
   │                                     ├─────────────────────────────┤
   │                                     │ Herramienta uv instalada     │
   │                                     │ (gestiona dependencias y env)│
   │                                     ├─────────────────────────────┤
   │                                     │ Dependencias Python         │
   │                                     │ instaladas mediante uv sync │
   │                                     ├─────────────────────────────┤
   │                                     │ Código fuente de la app      │
   │                                     │ (carpeta src/)               │
   │                                     ├─────────────────────────────┤
   │                                     │ Configuración de Streamlit   │
   │                                     │ (.streamlit/*.toml)          │
   │                                     ├─────────────────────────────┤
   │                                     │ ENTRYPOINT: uv run streamlit │
   │                                     │ CMD: src/main.py             │
   │                                     └─────────────┬───────────────┘
   │                                                   │
[Navegador Web]                                        │
   └── HTTP/HTTPS ─────────────────────────────────────┘
(Puerto 80 con una url que termina con "/series") 
             │
             ▼
  	como va por el puerto 80, la solicitud la pilla el portero nginx, que ve que acaba en "/series", y por tanto la manda al puerto 8502
             │
             ▼
	Por tanto vía NGINX la solicitud HTTP del navegador acaba redirigiéndose al puerto 8502 del servidor.
             │
             ▼
	La solicitud web llega al contenedor Docker (el contenedor está ejecutando: uv run streamlit run src/main.py)
	dentro del contenedor es Streamlit quien la recibe y la procesa
             │
             ▼
        uv ejecuta
      `streamlit run src/main.py`
             │
             ▼
      Streamlit ejecuta el código Python necesario para generar la respuesta
             │
             ▼
      (Opcional) Conexión a Base de Datos
        ┌─────────────┐       ┌─────────────┐
        │   MySQL     │       │ PostgreSQL  │
        │ (Puerto 3306)│       │ (Puerto 5432)│
        └─────────────┘       └─────────────┘
             │
             ▼
       Streamlit envía la respuesta de vuelta a través de Docker al navegador
             │
             ▼
     Navegador recibe la interfaz web

```

```
Navegador → Solicitud HTTP → Docker (puerto 80 --> NGINX --> Puerto 8502) → Streamlit (dentro del contenedor) → Python ejecuta código → Respuesta HTTP → Navegador
```
