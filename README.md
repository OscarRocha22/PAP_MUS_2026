# PAP Movilidad Urbana Sustentable 2026

Repositorio del PAP (Proyecto de Aplicación Profesional) de Movilidad Urbana Sustentable 2026. Reúne los datos, el código y los reportes con los que se analizó la **movilidad ciclista** en el Área Metropolitana de Guadalajara (AMG) en general, así como un estudio puntual del **sistema de bicicletas públicas *MiBici***. Lo anterior se articuló mediante un análisis de opiniones ciudadanas en diversos medios, desde la lingüística de corpus y la datificación crítica.

## Proyectos

1. **Análisis de Noticias** (`1Noticias`): 878 notas periodísticas de medios locales (Ene. 2020 – Sep. 2026) sobre la bicicleta, las ciclovías y MiBici.
2. **Análisis de Redes Sociales** (`2Redes_Sociales`): 631 publicaciones de Facebook (agosto–noviembre 2026) con sus reacciones y comentarios destacados.
3. **Entrevistas Ciudadanas** (`3Entrevistas`): transcripciones de entrevistas a habitantes de distintos municipios del AMG sobre sus trayectos diarios y opinión de MiBici.

Cada carpeta incluye un documento de Word (`.docx`) con los resultados. Para consultar las conclusiones no es necesario usar el código, basta con leer los documentos. Sin embargo, también están disponibles las bases de datos que recopilamos de manera independiente y los códigos, con propósitos de reproducibilidad y profundización del análisis. 

## 📂 Estructura del repositorio

```
PAP_MUS_2026/
├── README.md                      <- Este archivo
├── pyproject.toml                 <- Librerías de Python del proyecto
├── uv.lock                        <- Versiones exactas de las librerías
├── .python-version                <- Versión de Python (3.12)
├── main.py                        <- Archivo de inicio (plantilla)
│
├── 1Noticias/
│   ├── 1Noticieros.docx           <- Reporte de resultados
│   ├── EDA.ipynb                  <- Análisis exploratorio de las notas
│   ├── fix_encoding.py            <- Corrige acentos y caracteres dañados
│   └── data/
│       ├── raw/                   <- Listado original de notas por año
│       ├── interim/               <- Notas con su texto descargado
│       ├── clean/                 <- Notas válidas, listas para analizar
│       └── error/                 <- Notas que no se pudieron descargar
│
├── 2Redes_Sociales/
│   ├── 2Redes Sociales.docx       <- Reporte de resultados
│   ├── facebook_analysis.ipynb    <- Análisis de publicaciones y reacciones
│   ├── data_pipeline.py           <- Convierte los datos de Facebook (JSON) a tabla (CSV)
│   ├── old_data_pipeline.py       <- Versión anterior del script (actualmente obsoleta)
│   └── data/
│       ├── raw/                   <- Datos originales descargados de Facebook
│       ├── processed/             <- Datos ordenados en tabla (obtenidos con data_pipeline.py)
│       └── clean/                 <- Texto limpio para AntConc y Tiresias
│
└── 3Entrevistas/
    └── 3Entrevistas Ciudadanas.docx  <- Transcripciones de las entrevistas
```

Los datos avanzan de `raw` (originales, nunca se modifican), a `processed` (primeros pasos de la limpieza y procesamiento) y por último a `clean` (listos para analizar).

## 🔍 Reproducibilidad: dónde están los datos y los reportes

Para comprobar el análisis, cada reporte puede contrastarse con los datos que lo respaldan:

| Proyecto | Reporte | Datos originales | Datos analizados | Análisis |
|----------|---------|------------------|------------------|----------|
| Noticias | `1Noticias/1Noticieros.docx` | `1Noticias/data/raw/` | `1Noticias/data/clean/` | `1Noticias/EDA.ipynb` |
| Redes Sociales | `2Redes_Sociales/2Redes Sociales.docx` | `2Redes_Sociales/data/raw/` | `2Redes_Sociales/data/clean/` | `2Redes_Sociales/facebook_analysis.ipynb` |
| Entrevistas | `3Entrevistas/3Entrevistas Ciudadanas.docx` | Las transcripciones están en el mismo documento | — | — |

En el proyecto de Noticias, las notas que no se pudieron descargar se conservan en `1Noticias/data/error/`, para que pueda verificarse qué quedó fuera del análisis y por qué.

## 📥 Cómo descargar los archivos

- **Un archivo:** ábrelo y usa el botón *Download* en la esquina superior derecha.
- **Todo el repositorio:** en la página principal, haz clic en el botón verde **Code** y elige **Download ZIP**.

Los `.docx` se abren en Word o Google Docs, y los `.csv` en Excel o Google Sheets.

## Ejecutar el código (opcional)

Se requiere Python 3.12 y [uv](https://docs.astral.sh/uv/).

```bash
git clone https://github.com/OscarRocha22/PAP_MUS_2026.git
cd PAP_MUS_2026
uv sync                                          # Instala las librerías
uv run python 2Redes_Sociales/data_pipeline.py   # Ejemplo: procesa los datos de Facebook
```

Los cuadernos `.ipynb` pueden abrirse en VS Code (extensión Jupyter) o en Google Colab.