# Análisis Exploratorio e Inferencial del Incumplimiento de Pago en Clientes de Tarjetas de Crédito
Descripción
Proyecto desarrollado para la asignatura Estadística Computacional-Curso MCDI501.

El objetivo consiste en aplicar técnicas de estadística descriptiva e inferencial sobre el conjunto de datos UCI Credit Card Default, con el fin de identificar factores asociados al incumplimiento de pago de clientes de tarjetas de crédito.

Dataset
UCI Credit Card Default Dataset

Contiene información de 30.000 clientes, incluyendo:

Características demográficas
Límite de crédito
Historial de pagos
Montos facturados
Pagos realizados
Incumplimiento de pago del mes siguiente
Variable objetivo:
1 = incumple el pago
0 = no incumple el pago
# Estructura del repositorio:

├── F1/

│   ├── F1_S1_MCDI501.ipynb

├── F2/

│   └── F2_S1_MCDI501.ipynb

├── F3/

│   └── F3_S2_MCDI501.ipynb

├── F4/

│   └── F4_S3_MCDI501.ipynb

├── data/

│   └── UCI_Credit_Card.csv

├── docs/

│   └── Formativa2_Informe_Final_Daniel_Castillo.pdf
│   └── Sumativa1_Analisis_Exploratorio_Inferencial_MCDI501.pdf
│   └── Sumativa2_Validación_Simulación_Remuestreo_Daniel_Castillo.pdf
│   └── Sumativa3_Modelamiento_Predictivo_Integrado_Daniel_Castillo.pdf

├── .gitignore
├── README.md
├── .requirements


## Análisis desarrollados

### Sumativa 1. Análisis Exploratorio e Inferencial
- Estadística descriptiva
- Clasificación de variables
- Calidad de datos
- Distribución de la variable objetivo
- Distribución de variables representativas
- Matriz de correlaciones
- Análisis bivariado
- Inferencia estadística
- Estimación puntual
- Intervalos de confianza al 95%
- Prueba t de Welch
- Prueba Chi-cuadrado de independencia

### Sumativa 2. Validación, simulación y remuestreo
- Bootstrap no paramétrico con 10.000 remuestras
- Intervalos de confianza Percentil y BCa
- Validación de pruebas mediante permutación
- Evaluación de estabilidad de correlaciones
- Simulación Monte Carlo de una cartera de créditos
- Análisis del efecto del tamaño muestral
- Estimación de error mediante Jackknife
- Análisis de robustez frente a valores extremos
- Reporte de resultados validados para futuras etapas de modelamiento

### Sumativa 3. Modelamiento predictivo integrado
- Manejo de datos faltantes
- Clasificación mediante regresión logística
- Selección de variables y construcción de modelos
- Evaluación de estabilidad mediante bootstrap
- Diagnóstico y evaluación predictiva
- Diagnósticos complementarios
- Evaluación modelo con ponderación de clases
- Análisis comparativo
- Síntesis
  
## Conclusiones generales

El proyecto permitió integrar herramientas estadísticas y computacionales para analizar el incumplimiento de pago en clientes de tarjetas de crédito.

Los resultados evidenciaron la importancia del historial de pagos y del límite de crédito como variables asociadas al incumplimiento.

Asimismo, las técnicas de remuestreo y simulación permitieron evaluar la estabilidad de las estimaciones, mientras que los modelos de regresión logística facilitaron la construcción de una herramienta predictiva para el análisis del riesgo crediticio.

Finalmente, se identificaron limitaciones en la detección de clientes incumplidores, por lo que se reconoce la necesidad de continuar mejorando el desempeño del modelo antes de su aplicación en decisiones crediticias reales.
  
# Instalar dependencias
pip install -r requirements.txt
#Ejecución

Sumativa 1:
jupyter notebook F2/F2_S1_MCDI501.ipynb

Sumativa 2:
jupyter notebook F3/F3_S2_MCDI501.ipynb

Sumativa 3:
jupyter notebook F4/F4_S3_MCDI501.ipynb

## Autor
Daniel Esteban Castillo Paillamil

Magíster en Ciencia de Datos e Inteligencia Artificial

Universidad Andrés Bello
