# Modelo-de-Prediccion-de-Particulas-PM2.5-Series-de-Tiempo
Este proyecto implementa un modelo de serie de tiempo univariada utilizando una red neuronal densa (Feedforward Neural Network) para predecir los niveles de partículas PM2.5 en Beijing.
### 1. Problema de Negocio

La calidad del aire, específicamente la concentración de partículas PM2.5, es un indicador crucial de la salud pública y el impacto ambiental. La capacidad de predecir estos niveles con anticipación puede ayudar a las autoridades a implementar medidas preventivas, alertar a la población y gestionar recursos de manera más eficiente. Este proyecto aborda la necesidad de un modelo predictivo para la concentración de PM2.5 basándose únicamente en sus valores históricos.

### 2. Datos Utilizados

Se utilizó el conjunto de datos `beijin_PM2.csv`, que contiene registros horarios de PM2.5 y otras variables meteorológicas de Beijing. Para este análisis, el enfoque se centró exclusivamente en la serie de tiempo de PM2.5.

**Preprocesamiento de Datos:**

*   **Carga de Datos:** Los datos se cargaron utilizando `pandas.read_csv`.
*   **Creación de Datetime:** Se combinaron las columnas de año, mes, día y hora para crear una columna `datetime` que asegura el orden cronológico de las observaciones.
*   **Manejo de Valores Faltantes:** Se eliminaron las filas donde el valor de `pm2.5` era `NaN` (no un número), ya que el modelo univariado depende directamente de esta serie. (Inicialmente, algunos datos de PM2.5 estaban faltantes en las primeras horas del 1 de enero de 2010).
*   **Visualización Inicial:** Se exploró la distribución de `pm2.5` mediante un boxplot y su evolución temporal con un gráfico de línea para identificar patrones o anomalías.
*   **División Entrenamiento/Prueba:** Se estableció una fecha de corte (`2014-01-01 00:00:00`) para dividir la serie en conjuntos de entrenamiento (hasta finales de 2013) y prueba (todo 2014).
*   **Estandarización:** Los valores de PM2.5 fueron estandarizados utilizando `StandardScaler` de scikit-learn. Es crucial aplicar `fit_transform` solo en el conjunto de entrenamiento y `transform` en el conjunto de prueba para evitar la fuga de información.
*   **Formato para Series de Tiempo:** Se implementó una función `crear_dataframe` para transformar la serie de tiempo en un formato adecuado para el entrenamiento de redes neuronales, donde cada observación `X(t)` se predice a partir de `r` observaciones previas (rezagos). Se utilizó un rezago de 7 (`r=7`).

### 3. Resultados Obtenidos

Se entrenó una red neuronal densa con la siguiente arquitectura:

*   **Capa de Entrada:** `Dense` con 32 unidades y activación `relu`.
*   **Capas Ocultas:** Dos capas `Dense` con 16 unidades cada una, también con activación `relu`.
*   **Dropout:** Una capa `Dropout` con una tasa del 20% para regularización.
*   **Capa de Salida:** `Dense` con 1 unidad para la predicción.

El modelo fue compilado utilizando `mean_absolute_error` como función de pérdida (recomendado para datos con outliers) y `RMSprop` como optimizador. Se entrenó por 20 épocas con un tamaño de lote de 16.

**Métricas de Desempeño:**

*   **Error Absoluto Medio (MAE) en el conjunto de prueba:** Aproximadamente 0.1386 (en valores estandarizados).
*   **R-squared en el conjunto de prueba:** 0.9441.

El alto valor de R-squared sugiere que el modelo explica una gran proporción de la varianza en los datos de prueba, indicando una buena capacidad predictiva. Las visualizaciones de las observaciones verdaderas versus las predichas y el diagrama de dispersión confirman una fuerte correlación entre ambas.

### 4. Limitaciones Encontradas

*   **Modelo Univariado Simple:** El modelo solo utiliza valores históricos de PM2.5. No considera otras variables importantes como DEWP, TEMP, PRES, Iws, etc., que podrían mejorar la precisión.
*   **Red Neuronal Densa:** Para series de tiempo, modelos como LSTM (Long Short-Term Memory) o GRU suelen ser más adecuados para capturar dependencias temporales a largo plazo que las redes densas simples.
*   **Manejo de Outliers:** Aunque se usó MAE como función de pérdida, la presencia de outliers significativos (como se observó en el boxplot) podría seguir afectando la robustez del modelo sin un tratamiento más específico.
*   **Falta de Validación Cruzada:** No se implementó validación cruzada para una evaluación más robusta del modelo, lo que podría llevar a una estimación sesgada del rendimiento.
*   **Hiperparámetros:** Los hiperparámetros (número de capas, unidades, rezago, épocas, batch size) se eligieron heurísticamente sin una optimización sistemática.
*   **Antigüedad de los Datos:** Los datos utilizados en este proyecto son de 2010 a 2014, lo que podría no reflejar las condiciones actuales o cambios recientes en los patrones de contaminación.

### 5. Siguientes Pasos Posibles

Para mejorar este proyecto, se sugieren los siguientes pasos:

*   **Considerar Datos Más Recientes:** Actualizar el conjunto de datos con información más reciente para asegurar la relevancia y precisión del modelo con respecto a las condiciones actuales.
*   **Modelos Multivariados:** Incorporar otras variables (`DEWP`, `TEMP`, `PRES`, `cbwd`, `Iws`, `Is`, `Ir`) como atributos adicionales en el modelo para aprovechar la información contextual.
*   **Modelos de Redes Recurrentes:** Experimentar con arquitecturas de redes neuronales más avanzadas para series de tiempo, como LSTM o GRU, que son capaces de modelar dependencias secuenciales complejas.
*   **Optimización de Hiperparámetros:** Utilizar técnicas como Grid Search o Random Search con validación cruzada para encontrar la combinación óptima de hiperparámetros del modelo.
*   **Ingeniería de Características:** Crear nuevas características a partir de las variables existentes (e.g., medias móviles, desviaciones estándar, indicadores estacionales) que puedan enriquecer el modelo.
*   **Análisis de Errores:** Realizar un análisis detallado de los errores de predicción para identificar patrones y posibles mejoras, especialmente en periodos con altos niveles de PM2.5 o cambios abruptos.
*   **Despliegue (Deployment):** Una vez que el modelo sea satisfactorio, considerar su despliegue en una plataforma en la nube para monitoreo y predicción en tiempo real.
