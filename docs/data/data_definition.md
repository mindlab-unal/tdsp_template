# Definición de los datos

## Origen de los datos

Los datos utilizados en este proyecto provienen del dataset público **Brain Tumor MRI Dataset**, disponible en la plataforma Kaggle.

Fuente oficial:

https://www.kaggle.com/datasets/masoudnickparvar/brain-tumor-mri-dataset

El conjunto de datos contiene imágenes de resonancia magnética (MRI) cerebral clasificadas en cuatro categorías:

- Glioma
- Meningioma
- Pituitary Tumor
- No Tumor

Los datos fueron descargados manualmente desde Kaggle en formato `.zip` y posteriormente organizados en carpetas para entrenamiento y prueba.

---

# Especificación de los scripts para la carga de datos

Los scripts utilizados para el procesamiento y carga de datos se encuentran organizados dentro del directorio:

```text
scripts/
```

La estructura relevante es la siguiente:

```text
scripts/
│
├── data_acquisition/
│   └── main.py
│
├── preprocessing/
│   └── main.py
│
├── eda/
│   └── main.py
│
├── training/
│   └── main.py
│
└── evaluation/
    └── main.py
```

## Descripción de scripts

### `scripts/data_acquisition/main.py`

Script encargado de:

- Descarga o lectura del dataset.
- Verificación de estructura de carpetas.
- Validación de imágenes.
- Organización inicial de datos.

---

### `scripts/preprocessing/main.py`

Script encargado de:

- Redimensionamiento de imágenes.
- Normalización de valores de píxel.
- Conversión de imágenes a tensores.
- Aplicación de transformaciones.
- Preparación de datos para entrenamiento.

---

### `scripts/eda/main.py`

Script encargado de:

- Exploración de datos.
- Visualización de imágenes.
- Distribución de clases.
- Estadísticas descriptivas.

---

### `scripts/training/main.py`

Script encargado de:

- Construcción del modelo CNN.
- Entrenamiento del modelo.
- Configuración de hiperparámetros.
- Guardado de pesos y métricas.

---

### `scripts/evaluation/main.py`

Script encargado de:

- Evaluación del modelo.
- Generación de métricas.
- Matriz de confusión.
- Reportes de desempeño.

---

# Referencias a rutas o bases de datos origen y destino

## Rutas de origen de datos

La estructura esperada del dataset es la siguiente:

```text
data/raw/
│
├── Training/
│   ├── glioma/
│   ├── meningioma/
│   ├── pituitary/
│   └── notumor/
│
└── Testing/
    ├── glioma/
    ├── meningioma/
    ├── pituitary/
    └── notumor/
```

Cada carpeta contiene imágenes MRI en formato `.jpg`.

---

### Base de datos de destino

- [ ] Especificar la base de datos de destino para los datos.
- [ ] Especificar la estructura de la base de datos de destino.
- [ ] Describir los procedimientos de carga y transformación de los datos en la base de datos de destino.