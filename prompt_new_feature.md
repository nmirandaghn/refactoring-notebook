El archivo @stats.ipynb contiene análisis exploratorio de datos poblacionales en @data.csv, enfocándose en métricas del año actual. Mantén el mismo análisis y gráficos, y mejora la estructura y documentación del notebook.

Revisa el notebook existente e identifica:

- Qué métricas poblacionales se calculan actualmente
- Qué visualizaciones se crean
- Qué transformaciones de datos se realizan
- Cualquier problema de calidad de código o ineficiencias

**Requisitos de Refactorización**

1. Estructura y Documentación del Notebook

   - Añade documentación apropiada y celdas markdown con encabezados claros y una breve explicación para cada sección
   - Organiza en secciones lógicas:
     - Introducción y Objetivos del Análisis
     - Carga de Datos y Configuración
     - Preparación y Transformación de Datos
     - Cálculo de Métricas Poblacionales (análisis demográfico, geográfico, socioeconómico)
     - Resumen de observaciones
   - Añade tabla de contenidos al inicio
   - Incluye diccionario de datos explicando columnas clave y términos poblacionales

2. Mejoras en la Calidad del Código

   - Crea funciones reutilizables con docstrings
   - Implementa nomenclatura y formato consistentes
   - Crea archivos Python separados:
     - poblational_metrics.py conteniendo solo cálculos de métricas poblacionales
     - data_loader.py para carga, procesamiento y limpieza de datos

3. Visualizaciones Mejoradas

   - Mejora todas las gráficas con:
     - Títulos claros y descriptivos
     - Etiquetas de ejes apropiadas con unidades
     - Leyendas donde sean necesarias
     - Tipos de gráficos apropiados para los datos
     - Incluye rango de fechas en títulos o pies de gráficas
     - Usa esquemas de colores consistentes orientados al análisis poblacional

4. Framework de Análisis Configurable
   El notebook muestra el cálculo de métricas para un rango de fechas específico (año completo de 2024 comparado con 2022 y 2023). Refactoriza el código para que los datos se filtren primero según mes y año configurables e implementa cálculos de métricas de propósito general.

**Entregables Esperados**

- Jupyter notebook refactorizado (stats_refactored.ipynb) con todas las mejoras
- Módulo de métricas poblacionales (poblational_metrics.py) con funciones documentadas
- Módulo de carga de datos (data_loader.py) con funciones de carga, procesamiento y limpieza
- Archivo de requisitos (requirements.txt) listando todas las dependencias
- Sección README explicando cómo usar el análisis refactorizado

**Criterios de Éxito**

- Código y notebook fáciles de leer (no uses íconos en las declaraciones de impresión o celdas markdown)
- Análisis configurable que funcione para cualquier rango de fechas
- Código reutilizable que pueda aplicarse a futuros conjuntos de datos
- Estructura mantenible que otros analistas puedan entender y extender fácilmente
- Mantener todos los análisis existentes mientras se mejora la calidad, estructura y usabilidad del notebook
- No asumir ningún umbral poblacional específico
