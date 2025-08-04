# 📊 Alura Store Latam - Predicción de Cancelación de Clientes

Este proyecto utiliza datos de ventas de tiendas online para analizar y predecir la cancelación de clientes.

## Pasos realizados en el proyecto

1. **Análisis exploratorio:**
   - Revisión de valores ausentes, duplicados y tipos de datos.
   - Visualización de valores únicos por columna categórica.

2. **Preprocesamiento:**
   - Selección de variables relevantes para el análisis de cancelación.
   - Transformación de variables categóricas a formato numérico (one-hot encoding).
   - Eliminación de columnas que no aportan valor (identificadores únicos).

3. **Balanceo de clases:**
   - Aplicación de técnicas como undersampling, oversampling y SMOTE para equilibrar la proporción de cancelación.

4. **Normalización y estandarización:**
   - Normalización y estandarización de variables numéricas para modelos sensibles a la escala.

5. **Análisis de correlación:**
   - Visualización de la matriz de correlación y detección de variables más relacionadas con la cancelación.

6. **Visualización dirigida:**
   - Gráficos de boxplot y scatter para explorar la relación entre variables como gasto total y cancelación.

7. **Modelos de predicción:**
   - Creación de dos modelos:
     - Regresión Logística (con normalización)
     - Random Forest (sin normalización)
   - Evaluación de ambos modelos con métricas: exactitud, precisión, recall, F1-score y matriz de confusión.
   - Análisis crítico y comparativo de los resultados, identificando posibles casos de overfitting o underfitting.

## Ejecución

1. Instala las dependencias necesarias:
   ```bash
   pip install pandas matplotlib seaborn scikit-learn imblearn
   ```
2. Ejecuta el notebook `AluraStoreLatam.ipynb` en Jupyter Notebook o Google Colab.

---
*Desarrollado para el Challenge ONE - Data Science | Alura Latam + Oracle*