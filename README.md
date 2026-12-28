# Brechas en el financiamiento público de ciencia en Chile (ANID 2016–2024)

[![Abrir en Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/MatCif/chile-ctci-gap-analisis/blob/main/AFE_Entregable_v2.ipynb)

Código y datos del trabajo de grado *Análisis de brechas en Ciencia, Tecnología, Conocimiento e Innovación (CTCI) en Chile y propuestas basadas en análisis descriptivo e inferencial*, para optar al grado de Magíster en Analítica de Negocios de la Universidad de Chile (Facultad de Economía y Negocios, 2026).

## Pregunta

¿Qué parte de las brechas en la adjudicación de fondos públicos de CTCI responde a diferencias previas de capacidad institucional, y qué parte podría asociarse a barreras persistentes por territorio o género?

El análisis integra microdatos de postulaciones y proyectos adjudicados de ANID con indicadores institucionales de CNED/SIES, y construye dos índices propios: el Índice de Capacidad Institucional (ICI) y el Índice de Potencial Académico (IPA).

## Hallazgos principales

- **Capacidad institucional:** es el factor que más pesa. En la descomposición de Mundlak, la capacidad histórica de cada institución se asocia fuertemente a los montos adjudicados (β ≈ 1,53, p < 0,001), mientras que las mejoras de un año a otro tienen un efecto pequeño y no significativo (β ≈ 0,11, p > 0,14). El patrón es consistente con dinámicas de ventaja acumulativa ("efecto Mateo").
- **Territorio:** los proyectos de la Región Metropolitana reciben montos 20,9% más altos, pero la diferencia baja a 0,7% y deja de ser significativa al comparar proyectos del mismo año e instrumento. Con controles de capacidad institucional queda en 4,2%, tampoco significativa. Aun así, algunas regiones muestran rezagos propios en la probabilidad de adjudicación, como Atacama (≈ −7,4 pp) y Los Lagos (≈ −3,6 pp).
- **Género:** no se observa una brecha en la probabilidad de adjudicar, ni en el total (OR ≈ 0,99) ni en áreas STEM (≈ −0,3 pp, p = 0,81). Entre quienes adjudican, los montos no son menores para las mujeres.

Los resultados son asociaciones condicionadas y no efectos causales. El detalle de especificaciones, supuestos y pruebas de robustez está en el notebook y en el informe.

## Contenido del repositorio

```text
.
├── AFE_Entregable_v2.ipynb   # pipeline completo: carga, limpieza, EDA, índices, modelos y pruebas de hipótesis
├── Public Data/              # datos de entrada (públicos)
├── requirements.txt
├── LICENSE
└── README.md
```

El notebook se ejecuta en orden y está organizado así:

1. Problema, objetivos e hipótesis
2. Carga y preparación de datos
3. Análisis exploratorio
4. Preprocesamiento (limpieza, deflactación a pesos de 2024, llaves canónicas, auditoría)
5. Definición formal de brechas e indicadores
6. Análisis de brechas por género, región e institución
7. Análisis estadísticos
8. Pruebas de hipótesis (modelos logit y OLS con errores agrupados, Wild Cluster Bootstrap, descomposición de Mundlak)

Las salidas intermedias (tablas y archivos CSV) se guardan en la carpeta `_salidas/`, que se crea al ejecutar.

## Datos

| Archivo | Fuente | Contenido |
|---|---|---|
| `POSTULACIONES_2016_2024.csv` | ANID | 119.237 postulaciones: instrumento, estado, sexo, región, disciplina OCDE |
| `BDH_HISTORICA.csv` | ANID | 44.143 proyectos adjudicados con montos |
| `BDH_BECAS SCH.csv` | ANID | 17.615 becas adjudicadas |
| `03_BaseINDICES_Indicadores (1).xlsx` | CNED / SIES | Indicadores institución–año: planta académica, infraestructura, acreditación, productividad |
| `Cuadro_IPC CORREGIDO.xlsx` | INE / Banco Central | Serie IPC para expresar montos en pesos reales de 2024 |
| `EST_REG_POB_TOT.xlsx` | INE | Población regional para indicadores per cápita |

Todos los datos provienen de fuentes públicas. Las bases de ANID incluyen nombres de investigadores tal como los publica la propia agencia. Su uso queda sujeto a los términos de cada fuente.

## Cómo ejecutarlo

**En Google Colab:** usa el botón "Abrir en Colab" de arriba. La primera celda instala las dependencias y la segunda descarga este repositorio con los datos.

**En tu computador (Python 3.12):**

```bash
git clone https://github.com/MatCif/chile-ctci-gap-analisis.git
cd chile-ctci-gap-analisis
python -m venv .venv
source .venv/bin/activate        # en Windows: .venv\Scripts\activate
pip install -r requirements.txt
jupyter notebook AFE_Entregable_v2.ipynb
```

Ejecuta el notebook desde la carpeta raíz del repositorio para que encuentre `Public Data/`. Los gráficos guardados en el notebook están comprimidos para que GitHub pueda mostrarlo. Al ejecutarlo se generan en resolución completa.

## Limitaciones

- El diseño es descriptivo y correlacional. Los ejercicios posteriores a la reforma de 2019 se interpretan como diagnósticos de inercia institucional, no como estimaciones de impacto.
- Varias series institucionales tienen cobertura hasta 2022. Para 2023–2024 se arrastra la última observación disponible (LOCF), con análisis de sensibilidad que excluye esos años.
- El universo se limita a universidades. Los Centros de Formación Técnica y los Institutos Profesionales quedan fuera porque no compiten regularmente en estos concursos.

## Corrección (diciembre de 2026)

El informe y la versión anterior reportaban −4,2 pp para las mujeres en áreas STEM. Ese cálculo usaba un área inferida por palabras clave, disponible para 9% de las postulaciones. Con la disciplina original de ANID, la diferencia es de −0,3 pp y no es significativa.

## Cómo citar

> Cifuentes, M. (2026). *Análisis de brechas en Ciencia, Tecnología, Conocimiento e Innovación (CTCI) en Chile y propuestas basadas en análisis descriptivo e inferencial* [Trabajo de grado, Magíster en Analítica de Negocios, Universidad de Chile]. https://github.com/MatCif/chile-ctci-gap-analisis

## Licencia

El código se distribuye bajo licencia MIT. Los datos de `Public Data/` pertenecen a sus respectivas fuentes.

## Contacto

Matías Cifuentes · [matcifuent@fen.uchile.cl](mailto:matcifuent@fen.uchile.cl) · [LinkedIn](https://www.linkedin.com/in/matiascifuentes/)
