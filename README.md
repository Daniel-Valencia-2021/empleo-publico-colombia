# 🏛️ Análisis del Empleo Público en Colombia
### Exploración, limpieza y visualización geoespacial de datos abiertos del Estado colombiano

---

## 📌 Descripción

Este proyecto analiza el **empleo público en Colombia** a partir de datos abiertos del portal [datos.gov.co](https://datos.gov.co), específicamente el dataset *"Cantidad de empleos y tipos de planta por entidad"*. El objetivo es transformar datos crudos del Estado en información clara y accionable: ¿qué entidades concentran más empleo? ¿qué sectores dominan? ¿cómo se distribuye geográficamente el aparato estatal colombiano?

El análisis cubre desde la limpieza y normalización de datos hasta visualizaciones interactivas con mapas de calor y análisis por región, incorporando herramientas de IA como asistente durante el proceso de desarrollo.

---

## 🗂️ Estructura del Proyecto

```
empleo_analisys/
│
├── data/
│   ├── raw/                         # Dataset original sin modificar
│   │   └── Cantidad_de_empleos_y_tipos_de_planta_por_entidad_20260505.csv
│   └── processed/                   # (disponible para versiones futuras)
│
└── notebooks/
    ├── 01_clean.ipynb               # Notebook principal: limpieza, análisis y visualización
    ├── mapa_entidades_colombia.html # Mapa base con marcadores por entidad
    ├── mapa_calor_empleos.html      # Mapa de calor de densidad de empleos
    ├── mapa_sectores_interactivo.html # Mapa por capas de sector
    ├── mapa_top10_entidades.html    # Mapa destacando las 10 entidades más grandes
    └── mapa_plotly_interactivo.html # Visualización geográfica interactiva con Plotly
```

---

## 📊 Dataset

| Atributo | Detalle |
|---|---|
| **Fuente** | [datos.gov.co](https://datos.gov.co) — Portal de Datos Abiertos de Colombia |
| **Registros** | 295 entidades públicas |
| **Variables** | 29 columnas |
| **Periodo** | 2026 |
| **Cobertura** | Nacional — incluye coordenadas geográficas por entidad |

**Variables clave analizadas:**
- `Sector` — sector al que pertenece la entidad
- `Clasificación Orgánica` — tipo de adscripción institucional
- `Tipo de Vinculación` — naturaleza del vínculo laboral
- `Cantidad total de cargos en Planta` — total de empleos por entidad
- `Latitud / Longitud` — coordenadas para análisis geoespacial

---

## 🔍 Proceso de Análisis

### 1. Limpieza y Normalización
- Normalización de nombres de columnas (eliminación de caracteres especiales y acentos)
- Tratamiento de valores nulos: `tipo_de_vinculacion` (4 nulos → `"No especificado"`) y `Periodo Fijo` (1 nulo → `0`)
- Verificación de duplicados por nombre de entidad
- Creación de la columna `total_empleos` a partir de `Cantidad total de cargos en Planta`
- Clasificación geográfica por región a partir de coordenadas

### 2. Análisis Exploratorio (EDA)
- Distribución por sector (26 sectores únicos)
- Clasificación orgánica (ADSCRITAS, CABEZA DE SECTOR, VINCULADAS, etc.)
- Distribución por nivel (Nacional, Regional)
- Tipos de vinculación y naturaleza jurídica
- Ranking de entidades y sectores por volumen de empleo

### 3. Visualizaciones Estáticas
- Gráfica de barras: sectores con más entidades
- Gráfica de torta: distribución de tipos de vinculación
- Gráfica de barras horizontal: top 10 entidades por total de cargos
- Gráfica de barras horizontal: top 10 sectores por volumen de empleo

### 4. Visualizaciones Geoespaciales Interactivas
- Mapa base con marcadores escalados por número de empleos
- Mapa de calor (HeatMap) ponderado por volumen de cargos
- Mapa por capas filtrables por sector
- Mapa destacado del Top 10 con leyenda y popups detallados
- Scatter geo interactivo con Plotly Express

---

## 🔑 Hallazgos Principales

### 🏫 El Ministerio de Educación Nacional domina el empleo público
Con **332.370 cargos**, concentra más empleos que las siguientes 5 entidades combinadas. Esto refleja la magnitud del sistema educativo público colombiano y su presencia en todo el territorio nacional.

### 📋 Top 10 Entidades por Cargos

| # | Entidad | Total Cargos |
|---|---|---|
| 1 | Ministerio de Educación Nacional | 332.370 |
| 2 | Corte Suprema de Justicia | 30.800 |
| 3 | Fiscalía General de la Nación | 24.749 |
| 4 | UAESP (Dirección de Impuestos) | 21.937 |
| 5 | INPEC | 18.595 |
| 6 | SENA | 11.857 |
| 7 | Ecopetrol S.A. | 10.208 |
| 8 | ICBF | 9.308 |
| 9 | Banco Agrario de Colombia | 7.924 |
| 10 | Contraloría General de la República | 6.829 |

### 🌿 Ambiente y Desarrollo Sostenible: el sector con más entidades
Con 42 entidades adscritas, es el sector más fragmentado institucionalmente — aunque no el que más empleos concentra, lo que sugiere una estructura de muchas entidades pequeñas y especializadas.

### 🗺️ Concentración geográfica en la región Andina
La gran mayoría de entidades con coordenadas válidas se concentran en la región Andina (especialmente Bogotá), con presencia menor pero significativa en la región Caribe y escasa representación en Amazonía y Orinoquía — lo que refleja la centralización histórica del Estado colombiano.

### 🔗 Predominio de entidades ADSCRITAS
La clasificación orgánica más frecuente es ADSCRITAS, seguida de VINCULADAS y CABEZA DE SECTOR, lo que evidencia la estructura jerárquica del aparato estatal y la dependencia funcional de la mayoría de entidades respecto a un ministerio cabeza.

---

## 🛠️ Tecnologías Utilizadas

| Herramienta | Uso |
|---|---|
| **Python 3** | Lenguaje base del análisis |
| **Pandas** | Manipulación y transformación de datos |
| **NumPy** | Operaciones numéricas |
| **Matplotlib / Seaborn** | Visualizaciones estáticas |
| **Folium** | Mapas interactivos y mapa de calor |
| **Plotly Express** | Scatter geo interactivo |
| **Jupyter Notebook** | Entorno de desarrollo y presentación |
| **Claude AI / ChatGPT** | Asistencia en el desarrollo del análisis geoespacial |

---

## ▶️ Cómo Ejecutar el Proyecto

### Requisitos previos
```bash
pip install pandas numpy matplotlib seaborn folium plotly jupyter
```

### Pasos
```bash
# 1. Clonar el repositorio
git clone https://github.com/Daniel-Valencia-2021/empleo-publico-colombia
cd empleo-publico-colombia

# 2. Abrir el notebook
jupyter notebook notebooks/01_clean.ipynb
```

> ⚠️ El dataset debe estar en `data/raw/` con el nombre original. El notebook usa ruta relativa `../data/raw/`.

### Ver mapas interactivos sin ejecutar el notebook
Los archivos `.html` en la carpeta `notebooks/` se pueden abrir directamente en cualquier navegador sin necesidad de instalar nada.

---

## 🤖 Uso de Inteligencia Artificial

Este proyecto incorporó herramientas de IA (**Claude** y **ChatGPT**) como asistentes de desarrollo, particularmente en la construcción del módulo de visualización geoespacial con Folium y Plotly. El uso de IA permitió acelerar la implementación de mapas interactivos complejos, mantener el foco en el análisis de negocio y explorar soluciones técnicas más eficientes. Todo el código fue revisado, validado y ajustado manualmente.

---

## 📈 Próximas Mejoras

- [ ] Despliegue del análisis como dashboard web con **Streamlit**
- [ ] Incorporar datos históricos para análisis de tendencias temporales
- [ ] Análisis de correlación entre sector, región y volumen de empleo
- [ ] Integración con API de datos.gov.co para actualización automática

---

## 👤 Autor

**Daniel Alexis Valencia Nieves**
Ingeniero de Sistemas | Data Analyst
📧 davalencia616@gmail.com
🔗 [github.com/Daniel-Valencia-2021](https://github.com/Daniel-Valencia-2021)
📍 Medellín, Colombia

---

*Datos obtenidos de [datos.gov.co](https://datos.gov.co) — Portal de Datos Abiertos del Gobierno de Colombia.*
