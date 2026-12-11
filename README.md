#  Perceptrones Multicapa para la Predicción de Series Temporales Empíricas
**Opción B: Dataset Jena Climate**  

## Descripción General
Este proyecto aborda la predicción de series temporales empíricas mediante arquitecturas de **Perceptrones Multicapa (MLP)** aplicadas a datos meteorológicos reales del conjunto **Jena Climate** (`jena_climate_2009_2016.csv`, compuesto originalmente por `420,551` registros y `15` variables). 

A partir del flujo implementado en el *notebook*, el trabajo se centra en el análisis de tres variables continuas clave:
* **Temperatura (`T (degC)` → `x_Temp`)**
* **Presión atmosférica (`p (mbar)` → `y_Press`)**
* **Humedad relativa (`rh (%)` → `z_Hum`)**

## Metodología y Flujo de Trabajo
1. **Auditoría de Integridad y Exploración de Datos:**
   * Verificación de valores nulos (`NaN`), marcas de tiempo duplicadas (`327` en el dataset completo) y regularidad temporal en intervalos de `10` minutos.
   * Análisis estadístico descriptivo para identificar rangos físicos, valores atípicos (*outliers*) o posibles valores centinela.
   * Validación específica sobre el tramo seleccionado para confirmar la ausencia de nulos, duplicados o saltos de `10` minutos en dicha ventana.
2. **Construcción de la Secuencia 3D:**
   * Mapeo de las variables meteorológicas seleccionadas hacia un espacio tridimensional `(x, y, z)` y extracción de una secuencia continua de **`1,500` pasos de tiempo** (`(1500, 3)`), preservando los datos originales sin interpolación ni imputación innecesaria al no existir valores faltantes en el segmento.
3. **Visualización y Modelado:**
   * Representación gráfica de la evolución temporal de las tres variables a lo largo de los `1,500` pasos para inspeccionar la dinámica climática del sistema.
   * Preparación del entorno científico y de *deep learning* en Python (`NumPy`, `Pandas`, `Matplotlib`, `scikit-learn` y `PyTorch`) para el entrenamiento, evaluación y visualización de modelos MLP (incluyendo el desarrollo del *Modelo B* en PyTorch).

## Stack Tecnológico
* **Lenguaje y cómputo:** Python, NumPy, Pandas
* **Aprendizaje automático y redes neuronales:** PyTorch (`torch`, `torch.nn`, `torch.optim`), scikit-learn
* **Visualización:** Matplotlib (`pyplot`, `Axes3D`)

