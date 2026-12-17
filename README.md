
# 💻 Predicciones de precios de ordenadores portátiles (Machine Learning 🧰)

## 📁 Estructura del repositorio

```text
├── data/
│   ├── raw/                  # Dataset original sin procesar
│   └── processed/            # Dataset con los datos procesados
│   └── train/                # Dataset de entrenamiento
│   └── test/                 # Dataset de evaluación
│ 
├── notebooks/
│   ├── 01_Fuentes.ipynb      # Adquisición de datos
│   ├── 02_LimpiezaEDA.ipynb  # Limpieza, transformaciones e ingeniería de variables (Feature Engineering)
│   └── 03_Entrenamiento_Evaluacion.ipynb     # Entrenamiento de modelos y evaluación
│   └── ...
│
├── src/                      # Scripts de Python
│   └── data_processing.py
│   └── training.py
│   └── evaluation.py
│   └── ...
│
├── models/                   
│   └── trained model.pkl     # Modelos entrenados 
│   └── model_config.yaml     # Configuración del modelo final
│   └── ...
│
├── app_streamlit/            # Despliegue del modelo 
│   └── app.py
│   └── requirements.txt
│   └── ...
│
├── docs/                     # Documentación adicional 
│   └── negocio.ppt
│   └── ds.ppt
│   └── memoria.md
│   └── ...
│
│
└── README.md
```

## 📈 Origen de los datos  

https://www.kaggle.com/datasets/ironwolf437/laptop-price-dataset/data

> laptop_price - dataset.csv

Este conjunto de datos contiene diversas especificaciones de ordenadores portátiles, así como el precio de cada dispositivo en euros; El objetivo es desarrollar 5 modelos de aprendizaje automático (machine learning) capaces de predecir los precios de dichos equipos.
El conjunto de datos incluye especificaciones de los portátiles, tales como el fabricante, modelo del producto, el tamaño y resolución de la pantalla, el fabricante y tipo de procesador, la memoria RAM, el almacenamiento (diferentes tipos de discos duros), el fabricante y tipo de la tarjeta gráfica, el sistema operativo, el peso del dispositivo y su precio.

> RangeIndex: 1275 entries, 0 to 1274  
> Data columns (total 15 columns)  
* Index
* 'Product' 
* 'TypeName' 
* 'Inches'
* 'ScreenResolution'
* 'CPU_Company' 
* 'CPU_Type'
* 'CPU_Frequency (GHz)' 
* 'RAM (GB)' 
* 'Memory'
* 'GPU_Company' 
* 'GPU_Type' 
* 'OpSys' 
* 'Weight (kg)' 
* 'Price (Euro)'