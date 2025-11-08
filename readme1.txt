# Proyecto: Análisis del Precio Spot de Energía en Colombia, Chile y España

Este proyecto analiza la variación del precio spot de la energía eléctrica en Colombia, comparándolo con los mercados de Chile y España. Incluye limpieza de datos, análisis exploratorio, visualización de resultados y predicción de precios mediante modelos de Machine Learning.

---

## Requisitos

Debe tener **Python 3** instalado (o usar Google Colab).
Descargar los archivos necesarios desde el repositorio de github
Antes de ejecutar el código, asegúrese de tener instaladas las siguientes librerías:

pip install pandas scikit-learn matplotlib requests numpy


---

## Archivos necesarios

Para ejecutar correctamente el código, debe tener los siguientes archivos en la misma carpeta del script o subirlos a su entorno de **Google Colab**:

- **chile1.csv** → Datos del mercado eléctrico chileno (nodo Alameda_66).
- **españa.csv** → Datos del mercado eléctrico español.
- **España2.csv** → Datos del mercado eléctrico español por Meses.
- (Opcional) Archivos generados desde las APIs del **SINEM** y **Coordinador Eléctrico Nacional (Chile)**.

---

## Estructura del proyecto

El código está organizado en las siguientes secciones:

1. **Importación y descarga de datos:**
   - Descarga de datos desde la API del **SINEM**.
   - Descarga de datos de embalses y vertimientos hídricos.
   - Carga de datos de Chile y España desde archivos CSV.

2. **Limpieza y procesamiento:**
   - Conversión de fechas a formato datetime.
   - Eliminación de valores nulos y duplicados.
   - Eliminación de outliers mediante desviación estándar.
   - Conversión de precios a **COP/kWh** usando tasas de cambio:
     - Chile: `USD/MWh → COP/kWh`
     - España: `EUR/MWh → COP/kWh`

3. **Análisis exploratorio:**
   - Series temporales del precio spot.
   - Boxplots anuales y mensuales.
   - Relación entre el precio spot y el nivel de embalses.
   - Comparaciones internacionales entre los tres mercados.

4. **Modelado predictivo:**
   - Modelos utilizados:
     - **Regresión Lineal**
     - **Random Forest Regressor**
   - Entrenamiento con datos hasta marzo de 2025 y predicción desde abril de 2025.
   - Cálculo de métricas: MAE y MSE.
   - Visualización de predicciones y valores reales.

5. **Visualización de resultados:**
   - Gráficos generados automáticamente (series temporales, boxplots, correlaciones y comparaciones internacionales).
   - Análisis comparativo del precio medio mensual de energía entre Colombia, Chile y España.

---

## Ejecución

### En Google Colab:
1. Suba los archivos  **chile1.csv** y **españa.csv**,**España2.csv** al entorno.
2. Ejecute las celdas en orden.
3. Los gráficos y resultados se mostrarán automáticamente.

### En entorno local:
1. Coloque los archivos en la misma carpeta que el script `.py`.
2. Ejecute el script con:

