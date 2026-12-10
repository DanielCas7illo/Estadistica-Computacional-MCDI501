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

├── data/

│   └── UCI_Credit_Card.csv

├── README.md

└── requirements.txt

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
- 
# Instalar dependencias
pip install -r requirements.txt
#Ejecución

Sumativa 1:
jupyter notebook F2/F2_S1_MCDI501.ipynb

Sumativa 2:
jupyter notebook F3/F3_S2_MCDI501.ipynb

## Autor
Daniel Esteban Castillo Paillamil

Magíster en Ciencia de Datos e Inteligencia Artificial

Universidad Andrés Bello
