# Chile CTCI Gap Analysis (ANID)

Diagnóstico reproducible de brechas en postulaciones y adjudicación de instrumentos ANID (Chile), integrando datos públicos y construyendo métricas/índices de capacidad institucional con desagregación territorial.

> Nota: este repositorio prioriza reproducibilidad y transparencia. Los análisis inferenciales (p. ej., post-2019) se reportan como **exploratorios** y están sujetos a supuestos y chequeos de robustez.

---

## Objetivo

Este proyecto busca:

- Caracterizar brechas en resultados de financiamiento público (postulación vs adjudicación) por **género**, **área (STEM/no-STEM)**, **territorio** e **institución**.
- Construir y documentar métricas/índices operativos (p. ej., capacidad institucional) para análisis comparado.
- Proveer un pipeline reproducible para limpieza, integración y análisis.

---

## Alcance y enfoque metodológico

- **Principal**: análisis **descriptivo** y **correlacional** (diagnóstico).
- **Complementario**: modelos inferenciales (p. ej., GLM/LPM; pruebas de robustez).
- **Exploratorio**: ejercicios tipo DiD/event study para periodos específicos cuando aplica (ver sección de limitaciones y supuestos en el informe).

---

## Datos

Este repositorio puede trabajar con:

- Datos públicos (p. ej., planillas y series agregadas).
- Extractos/archivos derivados generados por el pipeline.

### Carpeta de datos

- `data/public/`: datos públicos (opcionalmente versionados).
- `data/private/`: datos no versionados (ignorados por git).

**Importante**
- Si un archivo supera ~100 MB, usa **Git LFS** (ver “Archivos grandes”).
- Si no quieres versionar datasets, deja `data/` fuera del repositorio y utiliza scripts de descarga/ingesta.

---

## Estructura del repositorio

```text
.
├── README.md
├── requirements.txt
├── .gitignore
├── .gitattributes            # si usas Git LFS
├── notebooks/                # notebooks de exploración / ejecución ordenada
├── src/                      # funciones reutilizables (ETL, features, modelos)
├── data/
│   ├── public/               # datos públicos (opcional, versionado o con LFS)
│   └── private/              # NO subir (ignorado)
├── outputs/                  # resultados intermedios (idealmente no versionar)
└── reports/                  # informe(s) y tablas/figuras finales livianas
```

---

## Reproducibilidad: Quickstart

### 1) Crear entorno

**Opción A: venv**

```bash
python -m venv .venv
# Windows:
.venv\Scripts\activate
# Mac/Linux:
source .venv/bin/activate
```

### 2) Instalar dependencias

```bash
pip install -r requirements.txt
```

### 3) Ejecutar pipeline (sugerido)

Notebooks en orden (ejemplo):

- `notebooks/01_ingesta_y_limpieza.ipynb`
- `notebooks/02_integracion.ipynb`
- `notebooks/03_indices_y_features.ipynb`
- `notebooks/04_modelos_y_resultados.ipynb`

Si tienes scripts en `src/`, documenta aquí el comando principal. Ejemplo:

```bash
python -m src.pipeline --config configs/base.yml
```

---

## Archivos grandes (Git LFS)

Si vas a versionar datasets grandes (CSV/XLSX), habilita Git LFS:

```bash
git lfs install
git lfs track "*.csv"
git lfs track "*.xlsx"
git add .gitattributes
git commit -m "Configure Git LFS for datasets"
```

---

## Limitaciones (resumen)

- La interpretación principal es **diagnóstica** (descriptiva/correlacional).
- Cualquier ejercicio de “impacto” o cambio temporal debe leerse con cautela y depende de supuestos (p. ej., tendencias paralelas en DiD).
- Diferencias regionales e institucionales pueden estar afectadas por composición, tamaños muestrales y disponibilidad de covariables.

---

## Cómo citar

Si usas este repositorio, cita el proyecto así:

**APA**  
> Cifuentes, M. (2025). *Chile CTCI Gap Analysis (ANID): Diagnóstico reproducible de brechas* [Repositorio de software]. GitHub.

**BibTeX**
```bibtex
@misc{chile_ctci_gap_analysis,
  author       = {Matías Cifuentes},
  title        = {Chile CTCI Gap Analysis (ANID)},
  year         = {2025},
  publisher    = {GitHub},
  howpublished = {Repositorio de software}
}
```

---

## Contacto

- Autor: Matías Cifuentes  
- Email: matcifuent@fen.uchile.cl

