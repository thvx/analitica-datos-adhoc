# Analítica de datos para la retención de clientes Telco

Proyecto integrador del curso de Analítica de Datos. El objetivo de negocio es identificar perfiles asociados con la fuga de clientes (*churn*) y priorizar acciones de retención bajo un presupuesto limitado, estimando el valor que se podría conservar.

## Fuente de datos

- **Dataset:** IBM Telco Customer Churn, muestra ampliada de IBM Cognos Analytics.
- **Archivo local:** `data/raw/Telco_customer_churn.xlsx`, hoja `Telco_Churn`.
- **Tamaño validado:** 7,043 registros (clientes) y 33 columnas
- **Fuente y descarga:** [directorio oficial de datos de muestra de IBM](https://public.dhe.ibm.com/software/data/sw-library/cognos/mobile/C11/data/); [archivo Telco_customer_churn.xlsx](https://public.dhe.ibm.com/software/data/sw-library/cognos/mobile/C11/data/Telco_customer_churn.xlsx).
- **Documentación de IBM:** [descripción del conjunto Telco Customer Churn](https://community.ibm.com/community/user/blogs/steven-macko/2019/07/11/telco-customer-churn-1113?hlmlt=VT) y [archivos que componen la muestra](https://community.ibm.com/community/user/blogs/steven-macko/2019/07/10/new-base-samples-for-ibm-cognos-analytics-1113).

La muestra describe una empresa ficticia de telecomunicaciones en California y un corte correspondiente al tercer trimestre (Q3). IBM documenta campos de estado de cliente, cargos, servicios, satisfacción, `CLTV` y motivos de baja. El archivo usado en este proyecto fue validado como una sola hoja con las 33 columnas descritas en [`data_dictionary.md`](data_dictionary.md).

## Problema y enfoque analítico

La fuga de clientes reduce los ingresos recurrentes y el valor de la cartera. El análisis describe qué grupos presentan mayor churn, estima el riesgo individual de fuga y formula escenarios de asignación de presupuesto de retención. Las recomendaciones son analíticas y exploratorias: la efectividad de una oferta y su costo no se observan en este corte y deberán declararse como supuestos de escenarios. No se interpretarán asociaciones como causas probadas ni se afirmará un efecto causal de una campaña.

El archivo es un corte transversal de Q3, no una secuencia de observaciones mensuales. Los análisis de permanencia se harán por antigüedad (`Tenure Months`) y cohortes de antigüedad, no como tendencias temporales entre trimestres.

## Estructura del repositorio

```text
analitica-datos-adhoc/
├── data/
│   ├── raw/                        # Dataset original (descarga local; no versionado)
│   └── processed/                  # Archivos derivados de los notebooks
├── notebooks/
│   ├── 01_estadistica.ipynb
│   ├── 02_descriptivo_diagnostico.ipynb
│   ├── 03_predictivo.ipynb
│   └── 04_prescriptivo.ipynb
├── dashboard/                     # Tablero y exportación PDF
├── reports/                       # Informe y presentación
├── data_dictionary.md
├── requirements.txt
└── README.md
```

## Preparación local

1. Descarga `Telco_customer_churn.xlsx` desde el [directorio de IBM](https://public.dhe.ibm.com/software/data/sw-library/cognos/mobile/C11/data/) y colócalo en `data/raw/`.
2. Instala las dependencias indicadas en `requirements.txt`.
3. Ejecuta los notebooks en orden, desde `01_estadistica.ipynb` hasta `04_prescriptivo.ipynb`, para generar los archivos procesados y resultados.

La ejecución reproducible y las versiones de las dependencias se encuentran documentadas en `requirements.txt`.

## Uso de IA generativa

La asistencia de IA se registra por tarea, incluyendo el prompt o resumen del prompt, el resultado incorporado y cómo se validó.
