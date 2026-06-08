# Actividad 10 — Análisis de Proyecto Kaggle: Predicción de Abandono de Clientes

---

## Tabla de contenidos

- [Descripción del proyecto](#descripción-del-proyecto)
  - [Pipeline del análisis](#pipeline-del-análisis)
  - [Resultados principales](#resultados-principales)
- [Estructura del proyecto](#estructura-del-proyecto)
- [Librerías utilizadas](#librerías-utilizadas)
- [Cómo ejecutar el proyecto](#cómo-ejecutar-el-proyecto)
  - [Opción A — Con `uv` (recomendado)](#opción-a--con-uv-recomendado)
  - [Opción B — Google Colab](#opción-b--google-colab)
  - [Opción C — Jupyter clásico (Anaconda / pip)](#opción-c--jupyter-clásico-anaconda--pip)
  - [Opción D — VS Code](#opción-d--vs-code)

---

## Descripción del proyecto

Este proyecto analiza el notebook de Kaggle [**Bank Customer Churn Prediction**](https://www.kaggle.com/code/kmalit/bank-customer-churn-prediction) con el objetivo de predecir si un cliente bancario abandonará el banco (*churn*) en función de sus características demográficas y financieras.

El análisis replica el preprocesamiento estándar del notebook original como baseline y evalúa el impacto de **tres modificaciones independientes** en la etapa de preprocesamiento sobre las métricas del modelo.

### Pipeline del análisis

| Paso | Descripción |
|------|-------------|
| 1 | Carga del dataset y exploración inicial (EDA) |
| 2 | Visualizaciones: distribución de churn, churn por país/género, distribución de edad |
| 3 | **Baseline** — preprocesamiento estándar + métricas de referencia |
| 4 | **Experimento 1** — Feature Engineering: nueva variable `Balance_Salary_Ratio` |
| 5 | **Experimento 2** — Feature Selection: eliminación de `HasCrCard` |
| 6 | **Experimento 3** — Cambio de escalamiento: `StandardScaler` → `MinMaxScaler` |
| 7 | Tabla comparativa y gráfico de métricas por experimento |

### Resultados principales

El modelo base (Random Forest) alcanza una accuracy de **86.65%** y un F1-score de **0.578** para la clase minoritaria (churn). Las modificaciones evaluadas producen los siguientes resultados:

| Experimento | Accuracy | F1 clase 1 | Δ Accuracy | Δ F1 |
|-------------|----------|------------|------------|------|
| Baseline (original) | 86.65% | 0.5782 | — | — |
| Exp 1: + `Balance_Salary_Ratio` | 86.90% | 0.5868 | +0.25% | +0.0086 |
| Exp 2: − `HasCrCard` | 86.35% | 0.5794 | −0.30% | +0.0012 |
| Exp 3: `MinMaxScaler` | 86.70% | 0.5818 | +0.05% | +0.0036 |

El Experimento 1 produce la mayor mejora: combinar `Balance` y `EstimatedSalary` en un ratio de proporción aporta información que el modelo no podía capturar de las variables por separado.

---

## Estructura del proyecto

```
ai-actividad10-churn-prediction/
├── main.ipynb                  # Notebook principal con baseline y 3 experimentos
├── Churn_Modelling.csv         # Dataset (10,000 registros, 14 columnas)
├── pyproject.toml              # Dependencias del proyecto (uv)
├── uv.lock                     # Lockfile de versiones exactas
└── README.md
```

---

## Librerías utilizadas

Las dependencias están declaradas en `pyproject.toml` y requieren **Python 3.13 o superior**.

| Librería | Uso en el proyecto |
|----------|--------------------|
| `pandas` | Carga, limpieza y transformación del dataset |
| `numpy` | Operaciones numéricas auxiliares |
| `matplotlib` | Visualizaciones base |
| `seaborn` | Visualizaciones estadísticas |
| `scikit-learn` | Preprocesamiento, modelo Random Forest y métricas |
| `ipykernel` | Ejecución del notebook en entornos Jupyter / VS Code |

---

## Cómo ejecutar el proyecto

### Opción A — Con `uv` (recomendado)

`uv` es un gestor de entornos y dependencias para Python extremadamente rápido. Es el método recomendado porque lee el `pyproject.toml` y `uv.lock` para reproducir el entorno exacto.

**1. Instalar `uv`**

```bash
# macOS / Linux
curl -LsSf https://astral.sh/uv/install.sh | sh

# Windows (PowerShell)
powershell -ExecutionPolicy ByPass -c "irm https://astral.sh/uv/install.ps1 | iex"
```

Verifica la instalación:

```bash
uv --version
```

**2. Clonar o descomprimir el proyecto y navegar a la carpeta**

```bash
cd ai-actividad10-churn-prediction
```

**3. Crear el entorno virtual e instalar dependencias**

```bash
uv sync
```

Esto crea automáticamente un entorno `.venv/` con las versiones exactas del `uv.lock`.

**4. Lanzar Jupyter y abrir el notebook**

```bash
uv run jupyter notebook
```

Se abrirá el navegador. Haz clic en `main.ipynb` y ejecuta las celdas con **Shift + Enter** o usando *Kernel → Restart & Run All*.

---

### Opción B — Google Colab

No requiere instalación local. Solo necesitas una cuenta de Google.

1. Ve a [colab.research.google.com](https://colab.research.google.com)
2. Selecciona **Archivo → Subir notebook** y sube `main.ipynb`
3. Sube también `Churn_Modelling.csv` al panel lateral de archivos
4. En la primera celda, ajusta la ruta del CSV:
   ```python
   df_original = pd.read_csv('Churn_Modelling.csv')
   ```
5. Ejecuta todas las celdas con *Runtime → Run all*

> `pandas`, `numpy`, `matplotlib`, `seaborn` y `scikit-learn` ya vienen preinstalados en Colab.

---

### Opción C — Jupyter clásico (Anaconda / pip)

**Con Anaconda:**

```bash
conda create -n churn-env python=3.13
conda activate churn-env
conda install pandas numpy matplotlib seaborn scikit-learn jupyter
jupyter notebook
```

**Con pip:**

```bash
python -m venv .venv
source .venv/bin/activate        # Linux / macOS
.venv\Scripts\activate           # Windows

pip install pandas numpy matplotlib seaborn scikit-learn ipykernel jupyter
jupyter notebook
```

---

### Opción D — VS Code

1. Abre la carpeta del proyecto en VS Code
2. Instala la extensión **Jupyter** (Microsoft) si no la tienes
3. Abre el archivo `main.ipynb` — VS Code lo mostrará como notebook
4. En la esquina superior derecha, selecciona el intérprete de Python de tu entorno (`.venv` si usaste `uv sync`)
5. Ejecuta las celdas con el botón ▶ o con **Shift + Enter**

> Si usaste `uv sync`, el entorno ya está en `.venv/`. VS Code lo detecta automáticamente al abrir la carpeta.