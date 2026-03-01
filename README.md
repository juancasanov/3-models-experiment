# 🤖 Proyecto de Inteligencia Artificial

Este repositorio contiene el desarrollo de una actividad práctica para la materia de **Inteligencia Artificial**. El objetivo es entrenar y evaluar tres modelos de aprendizaje supervisado utilizando datasets de aproximadamente 6000 registros cada uno.

---

## 📂 Estructura del Proyecto

El proyecto sigue una organización modular:

- `data/`: Contiene los datasets originales (`raw`) y los preprocesados (`processed`).
- `notebooks/`: Jupyter Notebooks con el flujo de análisis, entrenamiento y métricas.
- `src/`: Funciones auxiliares para limpieza de datos o utilitarios.
- `requirements.txt`: Lista de dependencias necesarias para replicar el entorno.

---

## 🚀 Configuración del Entorno

Para ejecutar los modelos localmente, sigan estos pasos:

1. **Clonar el repositorio:**

   ```bash
   git clone https://github.com/juancasanov/3-models-experiment.git

   cd 3-models-experiment
   ```

2. **Crear un entorno virtual:**
   ```bash
    python -m venv venv
    # En Windows:
    .\venv\Scripts\activate
    # En Mac/Linux:
    source venv/bin/activate
   ```
   O con conda

    ```bash
    # 1. Crear el entorno con una versión específica de Python
    conda create --name env_ia python=3.10

    # 2. Activar el entorno
    conda activate env_ia
    ```

2. **Instalar dependencias:**
   ```bash
    pip install -r requirements.txt
   ```
----
## Datasets utilizados

### Clasificación Multiclase
- **Nombre:** Healthcare Dataset
- **Fuente:** [Kaggle — Healthcare Dataset](https://www.kaggle.com/datasets/prasad22/healthcare-dataset)
- **Archivo esperado:** `data/raw/healthcare_dataset.xlsx`
- **Descripción:** Dataset sintético de registros hospitalarios con 36,865 registros 
  y 15 columnas. Variable objetivo: `Test Results` (Normal, Abnormal, Inconclusive)
- **Nota:** El dataset no está incluido en el repositorio por su tamaño. 
  Descargarlo desde Kaggle y ubicarlo en `data/raw/` antes de ejecutar el notebook.