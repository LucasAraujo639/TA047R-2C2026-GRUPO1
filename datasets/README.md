# Carpeta de Datasets

Esta carpeta almacena todos los conjuntos de datos utilizados en los diferentes ejercicios del Trabajo Práctico, abarcando tanto los archivos originales provistos por la cátedra o descargados de fuentes oficiales como los datasets analíticos procesados generados durante el desarrollo.

## Contenido por Ejercicio

### 1. Ejercicio 1 (LEGO - Rebrickable)
Contiene los archivos CSV de la base de datos colaborativa de Rebrickable y las versiones consolidadas para el análisis:
- **Archivos base obligatorios:** `sets.csv`, `themes.csv`, `inventories.csv`, `inventory_parts.csv`.
- **Archivos adicionales:** `colors.csv`, `minifigs.csv`, `inventory_minifigs.csv` (u otros seleccionados para el análisis).
- **Datasets procesados:** Tablas analíticas integradas a nivel de set utilizadas para las preguntas de investigación y el clustering con K-Means.

### 2. Ejercicio 2 (AirBnB)
- Archivos originales y limpios del dataset de alojamientos (`Detailed Listings data`) de la ciudad asignada, preparados para la ejecución de los modelos de regresión.

### 3. Ejercicio 3 (Competencia Kaggle - Reservas Hoteleras)
- `train.csv`: Conjunto de datos de entrenamiento provisto para el desarrollo y validación local de los modelos.
- `test.csv`: Conjunto de datos de prueba para generar las predicciones requeridas para la competencia.
- Versiones intermedias de los datos tras aplicar las técnicas de ingeniería de características y preprocesamiento.

> **Nota:** Se recomienda no modificar ni renombrar los archivos originales de entrada para asegurar que las notebooks de la carpeta `notebooks/` se ejecuten de manera reproducible sin errores de ruta.
