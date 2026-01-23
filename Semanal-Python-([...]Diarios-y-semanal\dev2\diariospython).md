# Generar Semanal - Generador de Informes Semanales

## Descripción General

`generar_semanal.py` genera un informe financiero semanal en formato Word con datos de mercado, tablas y análisis. Automatiza el proceso de descarga de datos financieros, formato y creación de un documento profesional con gráficos, tablas y análisis estadístico.

El archivo word final con todas las tablas y los gráficos se crea ejecutando el siguiente archivo `.bat`: `Generar_SEMANAL_NUEVO.bat`
Este archivo ejecuta dos programas de Python:

```
cd "%USERPROFILE%\OneDrive - MINECO\General - SG An lisis Financiero-Teams\Diarios y semanal\dev2\diariospython"
c:/venvs/diario_uv/Scripts/python.exe generar_semanal.py

cd "%USERPROFILE%\OneDrive - MINECO\General - SG An lisis Financiero-Teams\Diarios y semanal\programas\semanal"
uv run main.py
```
El primer archivo es el `generar_semanal.py` que veremos a continuación.

Al final veremos el segundo archivo que se ejecuta, que es el que produce los gráficos y los pega en el archivo word. Este nuevo archivo se encuentra en esta dirección: `General - SG Analisis Financiero-Teams\Diarios y semanal\programas\semanal`

---

## Flujo de Trabajo Principal

La función `main()` orquesta la generación del informe en la siguiente secuencia:

1. **Parsear configuración** → Cargar configuración de `semanal.yaml`
2. **Descargar datos** → Obtener datos de mercado desde Eikon (si debug está desactivado)
3. **Crear documento** → Cargar plantilla Word
4. **Aplicar estilos** → Formatear título del documento con fecha actual
5. **Rellenar contenido** → Agregar secciones y tablas
6. **Agregar pie de página** → Incluir leyenda y disclaimers
7. **Guardar documento** → Exportar a archivo Word

---

## Funciones Clave y Sus Conexiones

```
main()
  ├── parse_config() 
  │   └── Lee la configuración de semanal.yaml
  │
  ├── download_data(date, **config)
  │   └── descargar_datos.generate_semanal_tables()
  │       ├── rics_semanal.semanal_rics (define series a descargar)
  │       └── tables_semanal.tables (define estructura de tabla)
  │
  ├── styles(document, date, **styles) 
  │   └── Formatea título del documento y fecha
  │
  ├── fill(document, formatted_date, **sections)
  │   └── _fill_tables(document, contents, base_path, formatted_date)
  │       └── generar_tablas_word.generate() → Crea tablas formateadas
  │
  ├── footer(document)
  │   └── _legend(document)
  │       └── highlight() → Colorea entradas de la leyenda
  │
  └── document.save() → Guarda archivo Word
```

### Detalles de Funciones

| Función                                                        | Propósito                                          | Parámetros Clave                                                                      |
| --------------------------------------------------------------- | --------------------------------------------------- | -------------------------------------------------------------------------------------- |
| `parse_config()`                                              | Carga configuración de `semanal.yaml`            | Ninguno                                                                                |
| `download_data(date, **config)`                               | Descarga datos financieros desde Eikon              | `date`: fecha objetivo, `config`: rutas y configuración                           |
| `styles(document, date, **styles)`                            | Formatea título y fecha del documento              | `document`: doc Word, `date`: fecha del informe, `styles`: opciones de formato   |
| `fill(document, formatted_date, **sections)`                  | Rellena documento con secciones y tablas            | `document`: doc Word, `formatted_date`: string fecha, `sections`: secciones YAML |
| `_fill_tables(document, contents, base_path, formatted_date)` | Carga y formatea tablas individuales                | `contents`: definiciones tabla, `base_path`: ruta a archivos feather               |
| `footer(document)`                                            | Agrega leyenda, disclaimers y firma                 | `document`: doc Word                                                                 |
| `_legend(document)`                                           | Crea leyenda de desviación con códigos de color   | `document`: doc Word                                                                 |
| `highlight(color, run)`                                       | Aplica color de fondo a textos                      | `color`: código RGB hex, `run`: objeto run Word                                   |
| `save(document, diary_type, date_fmt)`                        | Guarda documento en disco con lógica de reintentos | `document`: doc Word, `diary_type`: tipo informe, `date_fmt`: string fecha       |

---

## Módulos y Fuentes de Datos Importantes

| Módulo                          | Propósito                                      | Contenido Clave                                                          |
| -------------------------------- | ----------------------------------------------- | ------------------------------------------------------------------------ |
| **rics_semanal.py**        | Define qué series financieras (RICs) descargar | Diccionario con nombres de series como claves, códigos RIC como valores |
| **tables_semanal.py**      | Define estructuras de tabla y formato           | Configuraciones de tabla incluyendo títulos, bloques y unidades         |
| **units_semanal.py**       | Define reglas de formato y unidades para datos  | Decimales, símbolos de moneda, formato de porcentaje                    |
| **semanal.yaml**           | Archivo de configuración del informe           | Fecha, modo debug, rutas descarga, secciones del informe                 |
| **generar_tablas_word.py** | Maneja la generación de tablas Word            | Crea tablas con resaltado de desviación (rojo/verde)                    |
| **tesoro_tools.py**        | Funciones de utilidad                           | Verifica si fuente de datos Eikon está en ejecución                    |
| **template_diario.docx**   | Plantilla Word base                             | Documento inicial con estilos y formato                                  |

---

## Cómo Agregar una Nueva Serie

Para agregar una nueva serie financiera al informe semanal, sigue estos pasos en orden:

### Paso 1: Definir RICs en `rics_semanal.py`

Agrega tu nueva serie con sus identificadores financieros (RICs):

```python
semanal_rics = {
    # ... series existentes ...
  
    "tu_nueva_serie": {
        "RIC.CODE": "Nombre Mostrado",
        "RIC2.CODE": "Nombre Mostrado 2",
        "RIC3.CODE": "Nombre Mostrado 3",
    },
}
```

**Ejemplo - Agregar commodities europeos:**

```python
"commodities_eur": {
    "LCOc1": "Petróleo (Brent)",
    "GCc1": "Oro",
    "SIc1": "Plata",
},
```

---

### Paso 2: Definir Unidades y Formato en `units_semanal.py`

Agrega reglas de formato para tu serie (decimales, unidades, etc.):

```python
tu_nueva_serie = {
    "RIC.CODE": {"decimals": 2, "unit": "%"},
    "RIC2.CODE": {"decimals": 3, "unit": "€"},
    "RIC3.CODE": {"decimals": 1, "unit": "barriles"},
}
```

**Ejemplo:**

```python
commodities_eur = {
    "LCOc1": {"decimals": 2, "unit": "USD/bbl"},
    "GCc1": {"decimals": 2, "unit": "USD/oz"},
    "SIc1": {"decimals": 3, "unit": "USD/oz"},
}
```

---

### Paso 3: Definir Estructura de Tabla en `tables_semanal.py`

Crea una definición de tabla que referencie tu serie:

```python
tables: dict[str, Any] = {
    # ... tablas existentes ...
  
    "tu_nueva_serie": {
        "title": "",
        "heading": "Tu título de tabla aquí",
        "file_name": "tu_nueva_serie",
        "paragraph": None,
        "blocks": [
            {
                "block_name": "tu_nueva_serie",
                "units": units_semanal.tu_nueva_serie,
            },
        ],
        "block_sep": False,
        "axis": 0,
    },
}
```

**Explicación de Campos:**

- `heading`: Título mostrado arriba de la tabla en el documento Word
- `file_name`: Usado para guardar resultados intermedios
- `block_name`: Debe coincidir con la clave en `rics_semanal.py`
- `units`: Referencia al diccionario de unidades de `units_semanal.py`
- `block_sep`: Si separar bloques con líneas horizontales
- `axis`: 0 para filas, 1 para columnas

**Ejemplo:**

```python
"commodities_eur": {
    "title": "",
    "heading": "Variación semanal de materias primas",
    "file_name": "commodities_eur",
    "paragraph": None,
    "blocks": [
        {
            "block_name": "commodities_eur",
            "units": units_semanal.commodities_eur,
        },
    ],
    "block_sep": False,
    "axis": 0,
},
```

---

### Paso 4: Agregar a Secciones del Informe en `semanal.yaml`

Incluye tu tabla en la estructura del documento agregándola a una sección:

```yaml
sections:
  tu_seccion:
    title: Tu Título de Sección
    tables:
      - tu_nueva_serie
```

O agrega a una sección existente:

```yaml
sections:
  macro:
    title: Indicadores macroeconómicos
    tables:
      - tu_nueva_serie
```

**Ejemplo:**

```yaml
sections:
  materias_primas:
    title: Materias primas
    tables:
      - commodities_eur
```

También puedes agregar puntos destacados:

```yaml
sections:
  bullets:
    - Nombre de tu nueva sección
```

---

## Flujo de Datos

El flujo de datos completo para una nueva serie:

```
semanal.yaml
  ├── sections: materias_primas → incluye tabla "commodities_eur"
  │
  ↓
  
rics_semanal.py
  └── semanal_rics["commodities_eur"] = {códigos RIC}
  
  ↓
  
download_data(date, **config)
  └── descargar_datos.generate_semanal_tables()
      └── Consulta Eikon para códigos RIC
          └── Guarda en: tables/semanal/{YYYY-MM-DD}/commodities_eur_{YYYY-MM-DD}.feather
  
  ↓
  
tables_semanal.py
  └── tables["commodities_eur"] = {definición tabla}
  
  ↓
  
units_semanal.py
  └── commodities_eur = {reglas formato}
  
  ↓
  
_fill_tables()
  └── Lee archivo .feather
  └── generar_tablas_word.generate()
      └── Aplica formato de units_semanal.py
      └── Resalta desviaciones (rojo/verde)
      └── Inserta en documento Word
  
  ↓
  
Documento Word Final
```

---

## Archivo de Configuración (`semanal.yaml`)

Opciones de configuración clave:

```yaml
debug: False                    # Establecer a True para omitir descarga de datos
date: "2026-01-22"             # Fecha objetivo (dejar vacío para hoy)

styles:
  hour: "15:30"                # Timestamp del informe

download:
  tables_path: tables           # Directorio para datos de tabla
  historic_path: historic_semanal  # Directorio para datos históricos

sections:
  bullets: [...]               # Puntos de descripción rápida
  macro: {...}                 # Sección macro con tablas
  banca: {...}                 # Sección banca
  # ... otras secciones
```
# Creación de gráficos en el semanal 

Ruta de la carpeta que ejecuta el archivo `.bat` que crea el semanal: `General - SG Analisis Financiero-Teams\Diarios y semanal\programas\semanal"
uv run main.py`

## Descripción General

Este proyecto automatiza la generación de un informe semanal (documento Word) con análisis financiero detallado. Procesa datos financieros históricos, calcula indicadores derivados (variaciones, medias móviles, etc.), genera visualizaciones (gráficos de barras, líneas y curvas) y tablas, e integra todo en un documento Word profesional.

## Flujo de Ejecución

### 1. ENTRADA DE DATOS

**Archivos de entrada:**

- `flash.feather` → Datos históricos de variables financieras (ubicado en `DATA_PATH/historic_semanal/`)

**Formato:** DataFrame con índice MultiIndex (concepto, período, tipo, métrica) y columnas con fechas

---

### 2. PREPROCESAMIENTO (opcional, controlado por `preprocess=True/False`)

**Si `preprocess=True`:**

```
a) cheap_convert(old_file: Path) → pd.DataFrame
   Entrada: flash.feather (datos históricos antiguos)
   Proceso:
      - Lee archivo feather
      - Filtra períodos específicos (day, mtd, week, year, tariff_crisis)
      - Normaliza nombres de índice:
        * day → bday, week → ftd, year → ytd, etc.
      - Concatena datos absolutos y relativos
   Salida: DataFrame convertido al nuevo formato

b) read_config(PLOT_TEMPLATES / dependencies.yaml) → dict
   Salida: Configuración de dependencias entre variables

c) resolve_series([barh, line, type_curves, table configs], dependencies) → dict
   Entrada: Configuraciones de gráficos/tablas + dependencias
   Proceso: Identifica series independientes vs derivadas
   Salida: {
      "independent": [variables que existen en flash.feather],
      "dependent": [variables que se deben calcular]
   }

d) trim(independent_full_df) → pd.DataFrame
   Entrada: DataFrame con datos históricos completos
   Proceso: Elimina NaN al inicio y final
   Salida: DataFrame recortado

e) compute_derivate_series(dependent_config, trimmed_data) → pd.DataFrame
   Entrada: Configuración de cálculos + DataFrame recortado
   Proceso: Calcula variaciones, medias móviles, desviaciones, etc.
   Salida: DataFrame con todas las series derivadas

f) read_config(PLOT_TEMPLATES / offsets.yaml) → dict
   Salida: Configuración de ajustes (offsets) a aplicar

g) concat_derivate_series(full_df, derived_df, offsets_cfg) → pd.DataFrame
   Entrada: Datos históricos originales + series derivadas + offsets
   Proceso: Combina todos los datos y aplica ajustes
   Salida: DataFrame completo y ajustado

h) full_df.to_feather("derivates.feather")
   Salida: Archivo cacheado para reutilizar sin reprocesar
```

**Si `preprocess=False`:**

- Se salta directamente a la lectura de `derivates.feather` (paso 3)

---

### 3. PRE-RENDERIZADO (Generación de visualizaciones)

**Entrada:** `derivates.feather` (DataFrame con datos preparados)

```
a) full_df = pd.read_feather("derivates.feather")
   Salida: DataFrame con datos completos

b) trimmed_df = trim(full_df)
   Salida: DataFrame sin valores NaN en extremos

c) read_config(PLOT_TEMPLATES / barh_plots.yaml) → dict
   Salida: Configuración de gráficos de barras

d) plot_barh_charts_from_flash(IMAGES_PATH, full_df, barh_config)
   Entrada: Datos completos + configuración
   Proceso: Itera sobre definiciones de gráficos, genera PNG
   Salida: Imágenes en ./compiled/images/barh_*.png

e) read_config(PLOT_TEMPLATES / line_plots.yaml) → dict
   Salida: Configuración de gráficos de líneas

f) plot_line_charts(IMAGES_PATH, trimmed_df, line_config)
   Entrada: Datos recortados + configuración
   Proceso: Genera gráficos de series temporales
   Salida: Imágenes en ./compiled/images/line_*.png

g) read_config(PLOT_TEMPLATES / type_curves.yaml) → dict
   Salida: Configuración de curvas de tipos

h) plot_type_curves(IMAGES_PATH, trimmed_df, type_curves_config)
   Entrada: Datos recortados + configuración
   Proceso: Genera gráficos de distribuciones/perfiles
   Salida: Imágenes en ./compiled/images/type_curve_*.png

i) read_config(PLOT_TEMPLATES / tables.yaml) → dict
   Salida: Configuración de tablas a generar

j) generate_tables_from_flash(TABLES_PATH, full_df, tables_config)
   Entrada: Datos completos + configuración
   Proceso: Extrae datos y los serializa en feather
   Salida: Tablas en ./compiled/tables/bancos_*.feather, bolsas_*.feather, etc.
```

---

### 4. RENDERIZADO (Generación del documento Word final)

```
a) docx.Document(BASE / "template.docx")
   Entrada: Plantilla base de documento Word
   Salida: Documento abierto en memoria

b) read_config(BASE / "template.yaml", loader=TemplateLoader) → dict
   Entrada: Configuración de plantilla
   Proceso: Parsea estructura del documento con loader personalizado
   Salida: {
      "report": Report object (contiene referencias a imágenes, tablas, etc.)
   }

c) report.render(document)
   Entrada: Documento Word + configuración de renderizado
   Proceso:
      - Busca placeholders en el documento
      - Inserta imágenes desde ./compiled/images/
      - Inserta tablas desde ./compiled/tables/
      - Aplica formato y estilos
      - Actualiza metadata (fecha, autor, etc.)
   Salida: Documento completamente renderizado

d) document.save(DOCUMENT_PATH)
   Entrada: Documento renderizado
   Proceso: Serializa a disco
   Salida: archivo .docx
```

---

### 5. SALIDA

**Archivo generado:**

- **Ubicación**: `OneDrive - MINECO/General - SG Análisis Financiero-Teams/Diarios y semanal/Diario Python/semanal YYYYMMDD.docx`
- **Contenido**: Informe Word con:
  - Gráficos compilados (barras, líneas, curvas)
  - Tablas de referencia formateadas
  - Análisis financiero semanal
  - Metadata con fecha actual

---

### Diagrama Simplificado

```
ENTRADA
   │
   ├─→ flash.feather (datos históricos)
   │
   └─→ PREPROCESAMIENTO
       ├─ cheap_convert() → normaliza formato
       ├─ resolve_series() → identifica variables
       ├─ trim() → limpia datos
       ├─ compute_derivate_series() → calcula indicadores
       ├─ concat_derivate_series() → combina todo
       └─ Guarda derivates.feather
           │
           └─→ PRE-RENDERIZADO
               ├─ plot_barh_charts_from_flash()
               ├─ plot_line_charts()
               ├─ plot_type_curves()
               └─ generate_tables_from_flash()
                   │
                   └─→ RENDERIZADO
                       └─ Report.render()
                           │
                           └─→ SALIDA
                               └─ semanal YYYYMMDD.docx
```

## Rutas de Datos

| Tipo                              | Ruta                                                                                                                 |
| --------------------------------- | -------------------------------------------------------------------------------------------------------------------- |
| **Datos históricos**       | `OneDrive - MINECO/General - SG Análisis Financiero-Teams/Diarios y semanal/dev2/diariospython/historic_semanal/` |
| **Plantillas de gráficos** | `./plot_templates/`                                                                                                |
| **Imágenes generadas**     | `./compiled/images/`                                                                                               |
| **Tablas compiladas**       | `./compiled/tables/`                                                                                               |
| **Documento de salida**     | `OneDrive - MINECO/General - SG Análisis Financiero-Teams/Diarios y semanal/Diario Python/`                       |

## Funciones Principales

### `index_replace(old: str, new: str, index: pd.MultiIndex) -> pd.MultiIndex`

**Descripción:** Reemplaza valores en un índice múltiple de pandas.

**Entrada:**

- `old` (str): Valor a buscar en el índice
- `new` (str): Valor de reemplazo
- `index` (pd.MultiIndex): Índice múltiple de pandas

**Salida:**

- `pd.MultiIndex`: Índice con los valores reemplazados

**Uso:** Se utiliza durante la conversión de datos para renombrar etiquetas de índice (ej. "day" → "bday", "week" → "ftd").

---

### `cheap_convert(old_file: Path) -> pd.DataFrame`

**Descripción:** Convierte un archivo feather antiguo al nuevo formato, aplicando transformaciones de índice y filtros.

**Entrada:**

- `old_file` (Path): Ruta al archivo feather histórico (`flash.feather`)

**Salida:**

- `pd.DataFrame`: DataFrame con los datos convertidos

**Proceso interno:**

1. Lee el archivo feather antiguo
2. Filtra datos específicos (día, mes, semana, año, crisis arancelaria)
3. Aplica transformaciones de índice usando `index_replace`:
   - "day" → "bday" (business day)
   - "week" → "ftd" (from-to-date)
   - "year" → "ytd" (year-to-date)
   - "roll_var" → "roll_std"
   - "tariff_crisis" → "2025-04-02"
4. Concatena datos absolutos y retorna el DataFrame transformado

---

### `resolve_series() [tesorotools.dependencies.resolution]`

**Descripción:** Resuelve las dependencias entre series de datos configuradas.

**Entrada:**

- Lista de diccionarios de configuración (barh, line, type_curves, tables)
- Configuración de dependencias (`dependencies.yaml`)

**Salida:**

- Diccionario con series "independent" (variables base) y "dependent" (variables calculadas)

**Uso:** Determina qué datos ya existen en los datos históricos y cuáles necesitan ser calculados.

---

### `compute_derivate_series(dependent_config: dict, data: pd.DataFrame) -> pd.DataFrame`

**Descripción:** Calcula series derivadas (indicadores técnicos) a partir de los datos base.

**Entrada:**

- `dependent_config` (dict): Configuración de series a calcular
- `data` (pd.DataFrame): DataFrame con datos independientes recortados

**Salida:**

- `pd.DataFrame`: DataFrame con las series derivadas calculadas

**Ejemplos de cálculos:**

- Variaciones porcentuales
- Medias móviles
- Desviaciones estándar móviles
- Cambios acumulativos

---

### `concat_derivate_series() [tesorotools.dependencies.resolution]`

**Descripción:** Combina datos independientes y derivados aplicando ajustes de offset.

**Entrada:**

- `independent_df` (pd.DataFrame): Datos históricos completos
- `dependent_df` (pd.DataFrame): Series derivadas calculadas
- `offsets_config` (dict): Configuración de ajustes de desplazamiento
- `force_trim` (bool, opcional): Forzar recorte de datos

**Salida:**

- `pd.DataFrame`: DataFrame combinado y ajustado

**Uso:** Integra todas las series en un único DataFrame listo para visualización.

---

### `trim(data: pd.DataFrame) -> pd.DataFrame` [tesorotools.offsets.offsets]`

**Descripción:** Recorta datos eliminando valores NaN/vacíos al inicio y final.

**Entrada:**

- `data` (pd.DataFrame): DataFrame con datos históricos

**Salida:**

- `pd.DataFrame`: DataFrame recortado sin valores ausentes en los extremos

**Uso:** Se aplica antes de calcular series derivadas y antes de renderizar visualizaciones para asegurar que los gráficos muestren solo datos válidos.

---

### `plot_barh_charts_from_flash()` [tesorotools.artists.barh_plot]`

**Descripción:** Genera gráficos de barras horizontales a partir de la configuración.

**Entrada:**

- `images_path` (Path): Directorio donde guardar las imágenes
- `data` (pd.DataFrame): DataFrame con los datos
- `config_dicts` (dict): Configuración de gráficos (`barh_plots.yaml`)

**Salida:**

- Archivos PNG en `./compiled/images/`

**Uso:** Crea visualizaciones para comparar valores entre categorías.

---

### `plot_line_charts()` [tesorotools.artists.line_plot]`

**Descripción:** Genera gráficos de líneas para series temporales.

**Entrada:**

- `images_path` (Path): Directorio donde guardar las imágenes
- `data` (pd.DataFrame): DataFrame recortado con datos válidos
- `config_dicts` (dict): Configuración de gráficos (`line_plots.yaml`)

**Salida:**

- Archivos PNG en `./compiled/images/`

**Uso:** Visualiza la evolución de indicadores en el tiempo.

---

### `plot_type_curves()` [tesorotools.artists.type_curve]`

**Descripción:** Genera gráficos de curvas de tipos/perfiles.

**Entrada:**

- `images_path` (Path): Directorio donde guardar las imágenes
- `data` (pd.DataFrame): DataFrame recortado con datos válidos
- `config_dicts` (dict): Configuración de gráficos (`type_curves.yaml`)

**Salida:**

- Archivos PNG en `./compiled/images/`

**Uso:** Visualiza distribuciones y estructuras de datos financieros.

---

### `generate_tables_from_flash()` [tesorotools.artists.table]`

**Descripción:** Genera tablas de datos en formato feather.

**Entrada:**

- `tables_path` (Path): Directorio donde guardar las tablas
- `data` (pd.DataFrame): DataFrame con los datos
- `config_dicts` (dict): Configuración de tablas (`tables.yaml`)

**Salida:**

- Archivos feather en `./compiled/tables/`

**Uso:** Crea tablas de referencia (bancos, bolsas, deuda, materia primas) con diferentes formatos (normal, color, sombreado).

---

### `read_config()` [tesorotools.utils.config]`

**Descripción:** Lee archivos de configuración YAML.

**Entrada:**

- `config_path` (Path): Ruta al archivo YAML
- `loader` (type, opcional): Loader personalizado (ej. `TemplateLoader`)

**Salida:**

- dict: Diccionario con la configuración parseada

**Uso:** Carga todas las configuraciones de gráficos, tablas y dependencias.

---

### `Report.render()` [tesorotools.render.report]`

**Descripción:** Renderiza el informe final integrando imágenes, tablas y contenido en un documento Word.

**Entrada:**

- `document` (docx.Document): Documento Word template
- (Implícitamente accede a imágenes y tablas compiladas)

**Salida:**

- `docx.Document`: Documento completamente renderizado

**Uso:** Crea el documento Word final con toda la información visual.

---

## Archivos de Configuración

| Archivo               | Descripción                                                                      |
| --------------------- | --------------------------------------------------------------------------------- |
| `barh_plots.yaml`   | Define gráficos de barras horizontales (datos a mostrar, colores, etiquetas)     |
| `line_plots.yaml`   | Define gráficos de líneas (series temporales a graficar)                        |
| `type_curves.yaml`  | Define gráficos de curvas de tipos/distribuciones                                |
| `tables.yaml`       | Define tablas a generar (bancos, bolsas, deuda, materias primas)                  |
| `dependencies.yaml` | Define relaciones entre variables (cuáles son independientes, cuáles derivadas) |
| `offsets.yaml`      | Define ajustes de desplazamiento (offsets) para diferentes series                 |
| `template.yaml`     | Define la estructura del documento Word final                                     |
| `data.yaml`         | Información adicional sobre datos (si existe)                                    |

---

## Archivos de Entrada

| Archivo           | Descripción                                                            |
| ----------------- | ----------------------------------------------------------------------- |
| `flash.feather` | Datos históricos en formato Apache Feather (larga extensión temporal) |

---

## Archivos de Salida

### Compilados

- **`compiled/images/`**: Gráficos PNG (barras, líneas, curvas)
- **`compiled/tables/`**: Tablas en formato feather:
  - `bancos_*.feather` (Bancos: ESP, EUR)
  - `bolsas_*.feather` (Bolsas: USA, EUR, Other)
  - `deuda_*.feather` (Deuda: EUR)
  - `mmpp_*.feather` (Materias Primas)
  - Variantes: normal, `_color`, `_shade` (sombreado)

### Documento Final

- **Ubicación**: `OneDrive - MINECO/General - SG Análisis Financiero-Teams/Diarios y semanal/Diario Python/semanal YYYYMMDD.docx`
- **Contenido**: Informe semanal con:
  - Gráficos de barras (comparativas)
  - Gráficos de líneas (series temporales)
  - Gráficos de curvas (distribuciones)
  - Tablas de referencia
  - Análisis financiero del período

---

## Cómo Usar

### Ejecución completa (con preprocesamiento)

```python
python main.py
```

El script:

1. Convierte datos históricos antiguos al nuevo formato
2. Calcula series derivadas
3. Genera todas las visualizaciones
4. Crea el documento Word final

### Ejecución rápida (sin preprocesamiento)

Cambiar en `main.py`:

```python
preprocess = False  # Solo regenera gráficos y documento
```

Úselo cuando `derivates.feather` ya existe y los datos no han cambiado.