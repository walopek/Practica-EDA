# 🦠 Investigación exploratoria de un brote de salmonela: de NOIR al EDA

**Programa:** ARRABAL · Somos F5 · ST2 — Laboratorio individual  
**Propósito:** Transformar datos observacionales de un brote epidémico en un informe argumentado para una unidad de calidad y trazabilidad alimentaria.

---

## 📋 Descripción del proyecto

Este repositorio contiene un **Análisis Exploratorio de Datos (EDA)** desarrollado en Python sobre el conjunto de datos reales `Epi::S.typh` (brote de *Salmonella typhimurium* en Fionia, Dinamarca, 1996). 

El estudio corresponde a un diseño epidemiológico de **casos y controles emparejados** (136 participantes distribuidos en 47 conjuntos de emparejamiento). El objetivo técnico del laboratorio es aplicar correctamente las escalas de medida (**NOIR**), auditar la calidad del dato, analizar asociaciones bivariantes respetando los denominadores válidos y diferenciar **asociación, confusión y causalidad** antes de emitir recomendaciones de trazabilidad.

> **⚠️ Nota metodológica:** Al tratarse de un estudio de casos y controles emparejados (y no de una muestra aleatoria poblacional), las proporciones observadas de `case=1` **no** representan incidencia ni riesgo poblacional. Asimismo, las simulaciones didácticas utilizadas para ilustrar la paradoja de Simpson están separadas del dataset real.

---

## 📁 Estructura del repositorio

```text
├── datos/
│   └── S_typh_original.csv                  # Dataset original del brote (136 filas, 15 columnas)
├── figuras/
│   ├── 01_edad_IC95_planta7.png             # Odds Ratio e IC 95 % estratificados por tramo de edad
│   └── 02_simpson_ejemplo_FICTICIO.png      # Simulación didáctica sobre la paradoja de Simpson
├── notebooks/
│   └── ST2_EDA_Salmonella.ipynb             # Cuaderno principal con código, retos e interpretaciones
└── README.md                                # Documentación del proyecto
```

---

## 🧭 Etapas desarrolladas en el notebook

| Etapa | Competencia | Contenido principal |
|---|---|---|
| **0** | Inspección inicial y carga | Verificación de dimensiones (136 × 15) y granularidad (`id` vs. `set`). |
| **1** | Clasificación NOIR | Identificación de variables Nominales, Ordinales, de Intervalo y de Razón, y operaciones válidas. |
| **2** | Auditoría de calidad | Detección de duplicados y análisis de valores ausentes (`NaN`) sin imputar ceros falsos. |
| **3** | Análisis univariante | Tendencia central (media, mediana, moda), dispersión (IQR) y validación de valores extremos. |
| **4** | Análisis bivariante | Comparación de exposiciones (`plant7`, `fruit`, `poultry`) entre casos y controles con denominadores válidos. |
| **5** | Confusión e incertidumbre | Lectura de intervalos de confianza (IC 95 %), estratificación por edad y paradoja de Simpson. |
| **6** | Informe ejecutivo | Síntesis de hallazgos, limitaciones del diseño y propuesta de acciones de trazabilidad. |

---

## 🔍 Principales conclusiones del análisis

1. **Calidad y estructura:** El dataset cuenta con **136 individuos únicos** agrupados en **47 conjuntos (`set`)**. Las variables con mayor porcentaje de ausencia son `age` (14,0 %; 19 nulos) y `plant7` (9,6 %; 13 nulos, concentrados mayoritariamente en los casos).
2. **Perfil demográfico:** Para los 117 registros con edad conocida, la **mediana es de 18,0 años** (moda en 16,0 años y media en 24,99 años), siendo la mediana el mejor indicador del sujeto típico ante la asimetría de la distribución.
3. **Foco de trazabilidad (`plant7`):** Entre los datos válidos, el **74,36 % de los casos** (29/39) declaró exposición vinculada a `plant7`, frente al **39,29 % de los controles** (33/84). Esto justifica priorizar la auditoría de lotes, proveedores y controles microbiológicos en dicho punto, manteniendo la prudencia causal hasta realizar un análisis condicionado al emparejamiento (`set`).

---

## 🛠️ Requisitos y ejecución

* **Lenguaje:** Python 3.x
* **Librerías principales:** `pandas`, `numpy`, `IPython`

Para ejecutar el proyecto localmente:

```bash
# 1. Clonar el repositorio
git clone <URL_DE_TU_REPOSITORIO>

# 2. Acceder a la carpeta del proyecto
cd <NOMBRE_DEL_REPOSITORIO>

# 3. Abrir el cuaderno en Jupyter Notebook o VS Code
jupyter notebook notebooks/
```
