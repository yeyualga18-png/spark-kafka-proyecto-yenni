# spark-kafka-proyecto-yenni
El conjunto de datos de evaluación global del riesgo de terremotos y tsunamis es un conjunto de datos completo y preparado para el aprendizaje automático
# spark-earthquake-tsunami


## Descripción
Proyecto ejemplo que muestra cómo realizar:


- **Procesamiento Batch** con PySpark: limpieza, transformación y análisis exploratorio (EDA) sobre un dataset de terremotos y la columna de tsunami.
- **Procesamiento Streaming** (simulado) con Kafka y Spark Structured Streaming: un `producer` envía eventos (fila por fila) desde el CSV a un topic de Kafka y un job de Spark consume y procesa en tiempo real.


## Requisitos
- Python 3.8+
- Java 8 o 11 (para Spark y Kafka)
- Apache Spark 3.x
- Apache Kafka 3.x
- pip
- 


## Instalación de dependencias
```bash
pip install -r requirements.txt
