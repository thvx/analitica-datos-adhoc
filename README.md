# Analítica de datos para la retención de clientes Telco

Proyecto integrador de Analítica de Datos — Universidad Nacional Mayor de San Marcos, Facultad de Ingeniería de Sistemas e Informática, Escuela Profesional de Ingeniería de Software, ciclo X, semestre 2026-2.

**Autora:** Dafna Nicole Peña Manuyama.
**Modalidad:** Jurado Ad Hoc, trabajo individual. **Repositorio:** [analitica-datos-adhoc](https://github.com/thvx/analitica-datos-adhoc).

## Problema y objetivo

La fuga de clientes afecta la continuidad y el valor de una cartera de telecomunicaciones. El problema es identificar perfiles asociados con churn y organizar la atención cuando la capacidad de contacto es limitada. Se prioriza a clientes de **alto valor y alto riesgo**, se mantiene seguimiento de la experiencia de clientes de alto valor con menor riesgo, y se investigan oportunidades de crecimiento para clientes de menor valor y menor riesgo.

El objetivo analítico es caracterizar la muestra, diagnosticar patrones, estimar una probabilidad de la etiqueta de churn y comparar políticas de priorización con una optimización de capacidad. Las acciones por perfil son propuestas para investigar; no se estima que causen retención ni que generen ingresos.

## Datos y condiciones de uso

- **Fuente:** muestra IBM Telco Customer Churn para Cognos Analytics, relativa a una operadora ficticia de California.
- **Archivo:** [`data/raw/Telco_customer_churn.xlsx`](data/raw/Telco_customer_churn.xlsx), hoja `Telco_Churn`; [descarga directa](https://public.dhe.ibm.com/software/data/sw-library/cognos/mobile/C11/data/Telco_customer_churn.xlsx) y [directorio de muestras](https://public.dhe.ibm.com/software/data/sw-library/cognos/mobile/C11/data/).
- **Documentación de la muestra:** [IBM Cognos — Telco customer churn](https://community.ibm.com/community/user/blogs/steven-macko/2019/07/11/telco-customer-churn-1113).
- **Dimensión:** 7,043 clientes y 33 variables originales, numéricas y categóricas. Objetivo predictivo: `Churn Value` (1 = churn; 0 = permanece).
- **Periodo:** corte Q3; el archivo no incluye fechas de alta/baja ni snapshots sucesivos. La antigüedad no equivale a una serie temporal de calendario y no hay un horizonte prospectivo de predicción definido.
- **Integridad del archivo usado:** SHA-256 `bfd6e733055b7557884cb33bcbb8d5e5d628c5be339fbe58bea0701da9a25de8`.
- **Licencia:** la fuente consultada presenta el conjunto como muestra pública.
- **Privacidad:** los clientes son ficticios. `CustomerID` es una clave técnica usada para relacionar filas y se excluye de predictores. Geografía y datos demográficos se tratan con cautela; en datos reales se necesitarían minimización, control de acceso y revisión de identificación indirecta.

El [diccionario de datos](data_dictionary.md) documenta los 33 campos, sus dominios observados y las variables derivadas y exportadas. Se incluyen los archivos procesados para facilitar el flujo; su redistribución también queda sujeta a verificar los términos de la fuente.

## Calidad, transformaciones y límites

En la lectura inicial hay 7,043 IDs únicos, sin filas duplicadas completas. Once valores de `Total Charges` son cadenas vacías para clientes con cero meses de antigüedad: se convierten a cero. Los 5,174 nulos de `Churn Reason` corresponden a clientes sin churn y se conservan; las 20 razones informadas son posteriores a la baja. Los posibles valores extremos se revisan con IQR y no se eliminan automáticamente.

El notebook 2 forma tramos de antigüedad y segmentos valor-riesgo. El notebook 3 construye conteos de servicios, cargos por servicio y por antigüedad, transformaciones de tenure e interacciones de contrato, internet y pago. Imputación, escalamiento y codificación se ajustan dentro de cada pipeline de validación cruzada. Excluye de predictores la etiqueta textual, motivo, score existente, CLTV, identificadores y geografía; `Churn Reason` no está disponible como señal previa a una baja. Las fórmulas completas y campos de salida están en el [diccionario](data_dictionary.md).

El notebook 4 define valor alto usando la mediana de CLTV de clientes activos y riesgo alto con el umbral F1 elegido en train. Los cuadrantes OOF de la fase 4 no son iguales a los segmentos de fase 2, cuyo riesgo usa el score original. La capacidad de atención es un supuesto; las recomendaciones no muestran que una acción haya producido retención o crecimiento.

## Flujo y entregables analíticos

Ejecutar los notebooks **en orden**, desde el directorio raíz del proyecto o desde `notebooks/`:

| Fase | Notebook | Salida principal | Contenido |
|---|---|---|---|
| 1 | [01_estadistica.ipynb](notebooks/01_estadistica.ipynb) | `data/processed/telco_clean.csv` | Auditoría, limpieza, descriptivos, intervalos e hipótesis. |
| 2 | [02_descriptivo_diagnostico.ipynb](notebooks/02_descriptivo_diagnostico.ipynb) | `data/processed/telco_segmented.csv` | Permanencia, Pareto, segmentación y drill-down. |
| 3 | [03_predictivo.ipynb](notebooks/03_predictivo.ipynb) | `data/processed/telco_scored.csv` | Clasificación, validación cruzada, test, importancia y puntuaciones OOF. |
| 4 | [04_prescriptivo.ipynb](notebooks/04_prescriptivo.ipynb) | `data/processed/telco_prescriptive_plan.csv` | Cuadrantes, recomendaciones candidatas, optimización por capacidad y escenarios. |

La fase 4 usa `CustomerID` para unir las salidas de las fases 2 y 3. El archivo final tiene los clientes activos, cuadrante, ranking, acción candidata, motivo y selección de políticas; la selección indica capacidad asignada, no que la acción se haya ejecutado.

### Estructura

```text
analitica-datos-adhoc/
├── contexto/                    # Instrucciones del proyecto
├── data/
│   ├── raw/                     # XLSX de origen
│   └── processed/               # Cuatro archivos generados por las fases
├── notebooks/                   # 01 a 04
├── dashboard/                   # Destino del tablero
├── reports/                     # Destino del informe y presentación
├── data_dictionary.md
├── requirements.txt
├── .gitignore
└── README.md
```

Las carpetas vacías pueden no aparecer al clonar porque Git no almacena carpetas vacías. El tablero, el informe y la presentación son entregables separados y no se describen aquí como completados.

## Instalación y ejecución

La ejecución local documentada utiliza **Python 3.12.12** y las versiones fijadas en [`requirements.txt`](requirements.txt). Desde la raíz:

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
python -m ipykernel install --user --name telco-analitica --display-name "Python (telco-analitica)"
```

En Windows, activar el entorno con `.venv\Scripts\activate` en lugar de `source`. Abrir la carpeta en VS Code con las extensiones de Python y Jupyter, seleccionar el kernel **Python (telco-analitica)** y ejecutar todas las celdas de `01`, `02`, `03` y `04` en ese orden. También puede usarse una interfaz Jupyter instalada por separado. El primer notebook intenta descargar el XLSX de la fuente si no existe localmente; puede colocarse previamente en `data/raw/`.

En macOS, XGBoost puede necesitar el runtime OpenMP nativo: en Miniforge se puede instalar `llvm-openmp` desde conda-forge en el mismo entorno, o `libomp` mediante Homebrew. Reiniciar el kernel después. La búsqueda de hiperparámetros de la fase 3 consume más tiempo que las demás fases.

Las particiones, validación cruzada y selección aleatoria del modelo usan semilla 42. El test representa el 30% y es estratificado. Ejecutar de nuevo sobrescribe los CSV procesados; las salidas concretas pueden depender de versiones y plataforma. Para usar Jupyter sin VS Code, debe instalarse una interfaz compatible adicionalmente; `requirements.txt` fija el kernel y las librerías del análisis.

## Resultados de la ejecución documentada

- **Estadística:** 1,869 de 7,043 clientes (26.5%) registran churn. La tasa observada es 42.7% en contratos mes a mes y 2.8% en contratos de dos años; son asociaciones.
- **Diagnóstico:** el 20% de mayor CLTV entre churners representa alrededor del 27.7% de su CLTV agregado; el valor no sigue una concentración 80/20 en esta muestra.
- **Predicción:** XGBoost se seleccionó por Average Precision de validación cruzada (0.6906). En test obtuvo ROC-AUC 0.8583 y Average Precision 0.6686. Con umbral 0.31, precisión 55.7% y recall 77.2%; ese umbral equilibra F1 y no maximiza necesariamente beneficio.
- **Priorización:** con capacidad ilustrativa de 500, la prioridad estricta cubre los 442 clientes activos del cuadrante alto valor/alto riesgo. La política híbrida cubre el mismo grupo y completa la capacidad ordenando por riesgo × CLTV. Los valores de escenarios son ilustrativos, no clientes salvados.

Las métricas de clasificación se calculan sobre un test de la misma muestra; las puntuaciones OOF no sustituyen una evaluación en un periodo posterior. El `CLTV` es un índice del archivo con horizonte y unidad no confirmados. Las diferencias de churn por grupo, la importancia de variables y las recomendaciones no son evidencia causal. La supervivencia por antigüedad exige supuestos sobre duración y censura no verificables por completo en este corte.

## Ética y uso responsable

El proyecto usa datos ficticios para una evaluación académica. En datos reales se deben comprobar la base de uso y permisos, minimizar identificadores, limitar acceso y revisar riesgo de identificación indirecta. Es necesario revisar cobertura y errores por segmentos para evitar que atributos como dependientes o edad se conviertan en decisiones automáticas injustificadas. Las acciones de retención o crecimiento deben validarse mediante un piloto con grupo de comparación, métricas de aceptación, permanencia y valor incremental. La autora debe revisar y sustentar el análisis y las salidas de IA personalmente.

## Uso de IA generativa

Se utilizó **Codex / ChatGPT (OpenAI)** como apoyo para interpretar resultados, explorar alternativas, revisar fuentes y documentación, y corregir o refactorizar código. Los identificadores exactos de modelo para cada solicitud no están disponibles de forma completa. La tabla recoge preguntas y solicitudes relevantes registradas en la conversación; algunas se reproducen como extractos para facilitar su lectura.

La validación indicada corresponde a comprobaciones técnicas observables durante el trabajo. La **revisión, comprensión y validación final por la autora** permanece pendiente y no se atribuye automáticamente a ella.

| ID | Parte y objetivo | Prompt registrado o extracto | Apoyo y validación técnica observada |
|---|---|---|---|
| P-01 | Interpretar resultados predictivos | «explícame las métricas resultantes en comparación con la iteración previa. ¿cómo puedo mejorar el recall?» | Se interpretaron métricas y el intercambio entre precisión y recall; se contrastó la lectura con las tablas de test. |
| P-02 | Profundizar el diagnóstico | «¿hay algún otro concepto que merezca mayor atención/profundización dentro de este notebook en base a la información del dataset y/o cruces realizados?» | Se identificaron cruces y aspectos a investigar; se revisaron los conteos y se distinguieron asociaciones de causas verificadas. |
| P-03 | Mejorar resultados y variables | «dame alternativas para mejorar el feature engineering actual con el objetivo de mejorar la precisión» y «en base a los casos actuales del archivo adjunto, genera más casos de pruebas con diferentes parámetros por modelo predictivo» | Se exploraron transformaciones y parámetros, evaluando modelos con validación cruzada y test; se documentó que no todas las métricas mejoran simultáneamente. |
| P-04 | Refactorizar el análisis | «retira el PCA del notebook ya que no agrega valor significativo. Optimiza las funciones en las celdas 8-13 ya que incluye redundancia» | Se retiró la variante y se revisaron funciones, gráficos y ejecución del flujo predictivo. |
| P-05 | Solucionar un error | «el error que te comenté previamente sobre recall_test_umbral_050 persiste. cómo lo puedo corregir?» | Se revisaron los nombres de las métricas entre su cálculo y lectura, y se ejecutó el notebook para comprobar el resultado. |
| P-06 | Revisar fuentes y comparar resultados | «revisa estas fuentes y compara resultados. Señala los puntos en los que se pueda mejorar con base a estas fuentes» | Se contrastaron las cifras con el dataset y se documentaron diferencias metodológicas y límites de comparación. |
| P-07 | Evaluar estrategias prescriptivas | «qué otros enfoques podría aplicar a este notebook? Dame más ideas» | Se examinaron alternativas de capacidad, cuadrantes y acciones por perfil; se contrastaron con los requisitos de la fase prescriptiva. |
| P-08 | Actualizar y validar documentación | «actualiza el README en base a los cambios realizados en los últimos 3 commits, incluye las variables derivadas. Valida que los datos coincidan con el dataset original.» | Se contrastaron dominios con el XLSX y variables derivadas con notebooks y CSV; se verificó cobertura de columnas y enlaces locales. |

## Referencias

- [Muestra y descripción del dataset](https://community.ibm.com/community/user/blogs/steven-macko/2019/07/11/telco-customer-churn-1113).
- [Archivo original](https://public.dhe.ibm.com/software/data/sw-library/cognos/mobile/C11/data/Telco_customer_churn.xlsx).