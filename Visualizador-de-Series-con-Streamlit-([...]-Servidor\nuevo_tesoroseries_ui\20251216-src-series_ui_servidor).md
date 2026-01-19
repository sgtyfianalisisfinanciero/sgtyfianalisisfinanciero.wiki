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