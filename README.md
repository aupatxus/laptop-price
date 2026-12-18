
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
│   └── 03_Entrenamiento_Evaluacion.ipynb     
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

📌 Este conjunto de datos contiene diversas especificaciones de ordenadores portátiles, así como el precio de cada dispositivo en euros; El objetivo es desarrollar 5 modelos de aprendizaje automático (machine learning) capaces de predecir los precios de dichos equipos.  

⚙️ El conjunto de datos incluye especificaciones de los portátiles, tales como el fabricante, modelo del producto, el tamaño y resolución de la pantalla, el fabricante y tipo de procesador, la memoria RAM, el almacenamiento (diferentes tipos de discos duros), el fabricante y tipo de la tarjeta gráfica, el sistema operativo, el peso del dispositivo y su precio.

```
RangeIndex: 1275 entries, 0 to 1274
Data columns (total 15 columns):
 #   Column               Non-Null Count  Dtype  
---  ------               --------------  -----  
 0   Company              1275 non-null   str    
 1   Product              1275 non-null   str    
 2   TypeName             1275 non-null   str    
 3   Inches               1275 non-null   float64
 4   ScreenResolution     1275 non-null   str    
 5   CPU_Company          1275 non-null   str    
 6   CPU_Type             1275 non-null   str    
 7   CPU_Frequency (GHz)  1275 non-null   float64
 8   RAM (GB)             1275 non-null   int64  
 9   Memory               1275 non-null   str    
 10  GPU_Company          1275 non-null   str    
 11  GPU_Type             1275 non-null   str    
 12  OpSys                1275 non-null   str    
 13  Weight (kg)          1275 non-null   float64
 14  Price (Euro)         1275 non-null   float64
dtypes: float64(4), int64(1), str(10)
```

## 📈 Dataset con los datos procesados ⚖️
```
RangeIndex: 1275 entries, 0 to 1274
Data columns (total 91 columns):
 #   Column                                      Non-Null Count  Dtype  
---  ------                                      --------------  -----  
 0   Product                                     1275 non-null   str    
 1   Inches                                      1275 non-null   float64
 2   CPU_Frequency (GHz)                         1275 non-null   float64
 3   RAM (GB)                                    1275 non-null   int64  
 4   Weight (kg)                                 1275 non-null   float64
 5   Price (Euro)                                1275 non-null   float64
 6   Company_Acer                                1275 non-null   bool   
 7   Company_Apple                               1275 non-null   bool   
 8   Company_Asus                                1275 non-null   bool   
 9   Company_Chuwi                               1275 non-null   bool   
 10  Company_Dell                                1275 non-null   bool   
 11  Company_Fujitsu                             1275 non-null   bool   
 12  Company_Google                              1275 non-null   bool   
 13  Company_HP                                  1275 non-null   bool   
 14  Company_Huawei                              1275 non-null   bool   
 15  Company_LG                                  1275 non-null   bool   
 16  Company_Lenovo                              1275 non-null   bool   
 17  Company_MSI                                 1275 non-null   bool   
 18  Company_Mediacom                            1275 non-null   bool   
 19  Company_Microsoft                           1275 non-null   bool   
 20  Company_Razer                               1275 non-null   bool   
 21  Company_Samsung                             1275 non-null   bool   
 22  Company_Toshiba                             1275 non-null   bool   
 23  Company_Vero                                1275 non-null   bool   
 24  Company_Xiaomi                              1275 non-null   bool   
 25  TypeName_2 in 1 Convertible                 1275 non-null   bool   
 26  TypeName_Gaming                             1275 non-null   bool   
 27  TypeName_Netbook                            1275 non-null   bool   
 28  TypeName_Notebook                           1275 non-null   bool   
 29  TypeName_Ultrabook                          1275 non-null   bool   
 30  TypeName_Workstation                        1275 non-null   bool   
 31  PPI                                         1275 non-null   float64
 32  IPS                                         1275 non-null   bool   
 33  Retina                                      1275 non-null   bool   
 34  Full HD                                     1275 non-null   bool   
 35  Touchscreen                                 1275 non-null   bool   
 36  4K                                          1275 non-null   bool   
 37  Quad HD                                     1275 non-null   bool   
 38  CPU_Company_AMD                             1275 non-null   bool   
 39  CPU_Company_Intel                           1275 non-null   bool   
 40  CPU_Company_Samsung                         1275 non-null   bool   
 41  CPU_modelo_A10                              1275 non-null   bool   
 42  CPU_modelo_A12                              1275 non-null   bool   
 43  CPU_modelo_A4                               1275 non-null   bool   
 44  CPU_modelo_A6                               1275 non-null   bool   
 45  CPU_modelo_A8                               1275 non-null   bool   
 46  CPU_modelo_A9                               1275 non-null   bool   
 47  CPU_modelo_Atom                             1275 non-null   bool   
 48  CPU_modelo_Celeron                          1275 non-null   bool   
 49  CPU_modelo_Core M                           1275 non-null   bool   
 50  CPU_modelo_Core i3                          1275 non-null   bool   
 51  CPU_modelo_Core i5                          1275 non-null   bool   
 52  CPU_modelo_Core i7                          1275 non-null   bool   
 53  CPU_modelo_E-Series                         1275 non-null   bool   
 54  CPU_modelo_FX                               1275 non-null   bool   
 55  CPU_modelo_Otros                            1275 non-null   bool   
 56  CPU_modelo_Pentium                          1275 non-null   bool   
 57  CPU_modelo_Ryzen                            1275 non-null   bool   
 58  CPU_modelo_Xeon                             1275 non-null   bool   
 59  CPU_caracteristicas_CPU Alto rendimiento    1275 non-null   bool   
 60  CPU_caracteristicas_CPU Bajo consumo        1275 non-null   bool   
 61  CPU_caracteristicas_CPU Ultra bajo consumo  1275 non-null   bool   
 62  CPU_caracteristicas_Otras                   1275 non-null   bool   
 63  SSD_GB                                      1275 non-null   int64  
 64  HDD_GB                                      1275 non-null   int64  
 65  Flash_GB                                    1275 non-null   int64  
 66  Hybrid_GB                                   1275 non-null   int64  
 67  GPU_Company_AMD                             1275 non-null   bool   
 68  GPU_Company_ARM                             1275 non-null   bool   
 69  GPU_Company_Intel                           1275 non-null   bool   
 70  GPU_Company_Nvidia                          1275 non-null   bool   
 71  GPU_modelo_FirePro                          1275 non-null   bool   
 72  GPU_modelo_GeForce                          1275 non-null   bool   
 73  GPU_modelo_GeForce GTX                      1275 non-null   bool   
 74  GPU_modelo_HD Graphics                      1275 non-null   bool   
 75  GPU_modelo_Iris                             1275 non-null   bool   
 76  GPU_modelo_Otras                            1275 non-null   bool   
 77  GPU_modelo_Quadro                           1275 non-null   bool   
 78  GPU_modelo_Radeon                           1275 non-null   bool   
 79  GPU_modelo_Radeon Pro                       1275 non-null   bool   
 80  GPU_modelo_Radeon RX                        1275 non-null   bool   
 81  GPU_modelo_UHD Graphics                     1275 non-null   bool   
 82  OpSys_Android                               1275 non-null   bool   
 83  OpSys_Chrome OS                             1275 non-null   bool   
 84  OpSys_Linux                                 1275 non-null   bool   
 85  OpSys_Mac OS X                              1275 non-null   bool   
 86  OpSys_No OS                                 1275 non-null   bool   
 87  OpSys_Windows 10                            1275 non-null   bool   
 88  OpSys_Windows 10 S                          1275 non-null   bool   
 89  OpSys_Windows 7                             1275 non-null   bool   
 90  OpSys_macOS                                 1275 non-null   bool   
dtypes: bool(80), float64(5), int64(5), str(1)
```

## 🤖 modelos supervisados de regresión

* Regresión Lineal (simple y multiple): LinearRegression
    - MAE (Mean Absolute Error)
    - MAPE (Mean Absolute Percentage Error)
    - MSE (Mean Squared Error)
    - RMSE (Root Mean Squared Error)
    - R 2 Score: r2_score, .score()
* Regresión polinómica: PolynomialFeatures + LinearRegression

* Regresión regularizada Ridge
* Regresión regularizada Lasso 
* Elastic Net

    - Matriz de Confusión: confusion_matrix
    - Reporte de Clasificación: classification_report
    - Accuracy (Exactitud): accuracy_score(), score()
    - Precision (Precisión): precision_score 
    - Recall (Sensibilidad):  recall_score
    - Specificity (Especificidad)
    - F1-Score: f1_score
    - Curva ROC (Receiver Operating Characteristic) roc_curve
    - Curva AUC (Area Under the Curve) roc_auc_score

* Decision Tree Regression: DecisionTreeRegressor

Ensembles de Regresión:  
    * VotingRegressor  
    * BaggingRegressor  
    * Random Forest: RandomForestRegressor  
        - feature_importances_ (Importancia de las características)  
    * AdaBoostRegressor  
    * GradientBoostingRegressor  
    * XGBoost: XGBRegressor  
    * LightGBM  

* KNN (K-Nearest Neighbors) KNeighborsClassifier, KNN Regressor (KNeighborsRegressor)
* Support Vector Machines (SVM): Support Vector Regression (SVR) LinearSVR

* Hiperparámetros: GridSearch (GridSearchCV), Pipelines (SelectKBest()) y RandomizedSearch (RandomizedSearchCV(), n_iter)


## 🤖 modelos No Supervisados
* Análisis Clúster (Clustering)
    * K-Means 
    * Mini-Batch K-Means
    * DBSCAN

    - Inercia (kmeans.inertia_) 
    - Método del Codo (Elbow Method) 
    - Puntuación de Silueta (silhouette_score)

* Reducción de Dimensionalidad (Feature Reduction)
    * PCA (Principal Component Analysis)
