# Generar Semanal - Generador de Informes Semanales

## Descripción General

`generar_semanal.py` genera un informe financiero semanal en formato Word con datos de mercado, tablas y análisis. Automatiza el proceso de descarga de datos financieros, formato y creación de un documento profesional con gráficos, tablas y análisis estadístico.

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
