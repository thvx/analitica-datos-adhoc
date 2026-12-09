# Diccionario de datos — proyecto Telco Customer Churn

## Alcance y convenciones

El archivo `data/raw/Telco_customer_churn.xlsx`, hoja `Telco_Churn`, contiene **7,043 clientes y 33 columnas**. Cada fila representa un cliente de una operadora ficticia en California en un corte Q3; no contiene fecha individual de alta/baja ni observaciones repetidas. Los dominios siguientes corresponden a los valores observados en **este archivo** y distinguen mayúsculas. Los rangos son descriptivos, no validaciones universales.

`CustomerID` es una clave técnica ficticia utilizada para unir archivos, no una variable predictora. Los campos geográficos pueden ser sensibles en datos reales; se excluyen del modelo predictivo. Las descripciones de datos derivados indican cuándo un campo se calcula en memoria o se exporta.

## Variables originales y limpieza

| N.º | Variable | Tipo | Dominio observado / unidad | Significado |
|---:|---|---|---|---|
| 1 | `CustomerID` | Texto | 7,043 identificadores únicos | Clave técnica del cliente para relacionar archivos. |
| 2 | `Count` | Entero | `1` | Contador auxiliar por fila. |
| 3 | `Country` | Categórica | `United States` | País registrado. |
| 4 | `State` | Categórica | `California` | Estado registrado. |
| 5 | `City` | Texto | Ciudades del archivo | Ciudad registrada. |
| 6 | `Zip Code` | Texto | Código postal | Código postal; se lee como texto para preservar su formato. |
| 7 | `Lat Long` | Texto | Par de coordenadas | Latitud y longitud combinadas. |
| 8 | `Latitude` | Decimal | Grados | Latitud registrada. |
| 9 | `Longitude` | Decimal | Grados | Longitud registrada. |
| 10 | `Gender` | Categórica | `Male`, `Female` | Género registrado. |
| 11 | `Senior Citizen` | Categórica | `Yes`, `No` | Indicador de adulto mayor. |
| 12 | `Partner` | Categórica | `Yes`, `No` | Indicador de pareja. |
| 13 | `Dependents` | Categórica | `Yes`, `No` | Indicador de dependientes. |
| 14 | `Tenure Months` | Entero | 0–72 meses | Antigüedad observada; no es una fecha de alta. |
| 15 | `Phone Service` | Categórica | `Yes`, `No` | Suscripción a servicio telefónico. |
| 16 | `Multiple Lines` | Categórica | `Yes`, `No`, `No phone service` | Indicador de múltiples líneas; separa ausencia de telefonía. |
| 17 | `Internet Service` | Categórica | `DSL`, `Fiber optic`, `No` | Tipo de servicio de internet. |
| 18 | `Online Security` | Categórica | `Yes`, `No`, `No internet service` | Contratación de seguridad en línea. |
| 19 | `Online Backup` | Categórica | `Yes`, `No`, `No internet service` | Contratación de respaldo en línea. |
| 20 | `Device Protection` | Categórica | `Yes`, `No`, `No internet service` | Contratación de protección de dispositivos. |
| 21 | `Tech Support` | Categórica | `Yes`, `No`, `No internet service` | Contratación de soporte técnico. |
| 22 | `Streaming TV` | Categórica | `Yes`, `No`, `No internet service` | Contratación de streaming de televisión. |
| 23 | `Streaming Movies` | Categórica | `Yes`, `No`, `No internet service` | Contratación de streaming de películas. |
| 24 | `Contract` | Categórica | `Month-to-month`, `One year`, `Two year` | Tipo de contrato registrado. |
| 25 | `Paperless Billing` | Categórica | `Yes`, `No` | Indicador de facturación electrónica. |
| 26 | `Payment Method` | Categórica | `Electronic check`, `Mailed check`, `Bank transfer (automatic)`, `Credit card (automatic)` | Método de pago. |
| 27 | `Monthly Charges` | Decimal | 18.25–118.75; moneda no confirmada | Cargo mensual registrado. |
| 28 | `Total Charges` | Decimal tras limpieza | 0–8,684.80; moneda no confirmada | Cargos acumulados. Once celdas vacías en clientes con antigüedad cero se convierten a cero. |
| 29 | `Churn Label` | Categórica | `Yes`, `No` | Etiqueta textual de abandono; se excluye de predictores si `Churn Value` es el objetivo. |
| 30 | `Churn Value` | Entero binario | `1` = churn, `0` = permanece | Objetivo de clasificación. |
| 31 | `Churn Score` | Entero | 5–100 en esta muestra | Puntaje proporcionado en el archivo; se usa para segmentación descriptiva, no como predictor del proyecto. |
| 32 | `CLTV` | Entero | 2,003–6,500 en esta muestra | Índice estimado de valor de vida; escala y horizonte no verificados. Se usa para priorización, no como predictor. |
| 33 | `Churn Reason` | Texto / nulo | 20 motivos; nulo para 5,174 clientes sin churn | Motivo reportado después de la baja; no es predictor previo a la decisión. |

La limpieza conserva las 7,043 filas, recorta espacios, valida la correspondencia `Yes`/`No` con `1`/`0` y convierte a numéricos los campos requeridos. Los vacíos de `Total Charges` no aparecen necesariamente como nulos al leer Excel: se identifican también como texto vacío. Los valores extremos detectados mediante IQR se revisan y no se eliminan automáticamente.

## Fase 2: columnas de `telco_segmented.csv`

El archivo conserva las 33 columnas limpias y añade:

| Variable | Tipo / dominio | Criterio y significado |
|---|---|---|
| `tenure_group` | Categórica: `0–12 meses`, `13–24 meses`, `25–48 meses`, `49–72 meses` | Intervalos de `Tenure Months`: 0–12, 13–24, 25–48 y 49–72, ambos extremos incluidos en cada tramo indicado. |
| `risk_segment` | `Riesgo alto`, `Riesgo menor` | Alto si `Churn Score` es mayor o igual al percentil 75 calculado entre clientes con `Churn Value = 0` (66 en esta ejecución). |
| `value_segment` | `Valor alto`, `Valor menor` | Alto si CLTV es mayor o igual a la mediana de clientes con `Churn Value = 0` (4,620 en esta ejecución). |
| `value_risk_segment` | Cuatro etiquetas combinadas | Combina `risk_segment` y `value_segment`; es descriptivo y usa el score existente en el archivo, no el modelo predictivo OOF. |

La clasificación se asigna a todas las filas para análisis; los umbrales se calculan con los clientes que permanecieron. Los nombres de segmentos y sus cifras no son intercambiables con los cuadrantes OOF de la fase 4.

## Fase 3: variables predictivas calculadas en memoria

Además de las variables originales elegibles, se generan estas señales antes de la partición, exclusivamente a partir de valores de cada fila. Se imputan, escalan y codifican dentro del pipeline ajustado en cada pliegue. `Yes` se compara literalmente; las categorías de ausencia de servicio no cuentan como complemento contratado.

| Variable | Tipo | Fórmula / significado |
|---|---|---|
| `addon_count` | Entero | Número de `Yes` en `Multiple Lines`, seguridad, respaldo, protección de dispositivos, soporte, TV y películas. |
| `has_internet` | Binario | 1 si `Internet Service` no es `No`; 0 en caso contrario. |
| `total_service_count` | Entero | `addon_count + has_internet + 1` si `Phone Service = Yes`. |
| `tenure_log1p` | Decimal | `log(1 + max(Tenure Months, 0))`. |
| `avg_paid_per_tenure` | Decimal | `Total Charges / Tenure Months`; se usa 0 cuando tenure es 0 o el cociente es nulo. |
| `monthly_charge_per_service` | Decimal | `Monthly Charges / max(total_service_count, 1)`. |
| `fiber_month_to_month` | Binario | 1 si internet es `Fiber optic` y contrato `Month-to-month`. |
| `echeck_month_to_month` | Binario | 1 si pago es `Electronic check` y contrato `Month-to-month`. |
| `contract_internet` | Categórica | Concatenación de contrato e internet con separador ` \| `. |
| `contract_payment` | Categórica | Concatenación de contrato y método de pago con separador ` \| `. |
| `tenure_band` | Categórica | `0–6`, `7–12`, `13–24`, `25–48`, `49–72` meses. |

La codificación `OneHotEncoder(handle_unknown='ignore')` crea columnas internas para cada categoría aprendida; `StandardScaler` se ajusta a las variables numéricas después de imputar. Los identificadores, geografías, `Count`, `Churn Label`, `Churn Reason`, `Churn Score`, `CLTV` y el objetivo se excluyen de `X`.

## Fase 3: columnas de `telco_scored.csv`

El archivo contiene `CustomerID`, `Churn Value`, `CLTV`, `Monthly Charges`, `Contract` y `Tenure Months`, más:

| Variable | Tipo / dominio | Significado |
|---|---|---|
| `churn_probability_oof` | Decimal entre 0 y 1 | Probabilidad estimada con predicción fuera del pliegue para cada fila. No es validación temporal y los hiperparámetros fueron seleccionados previamente en train. |
| `churn_prediction_umbral_050` | Entero 0/1 | 1 si la probabilidad OOF es al menos 0.50. |
| `churn_prediction_umbral_cv_f1` | Entero 0/1 | 1 si la probabilidad OOF alcanza el umbral F1 seleccionado con OOF de train. |
| `threshold_cv_f1` | Decimal entre 0 y 1 | Umbral F1 elegido en train; 0.31 en la ejecución documentada. |
| `score_method` | Texto | Identifica esquema OOF y semilla, por ejemplo `OOF_5fold_seed42`. |

## Fase 4: columnas de `telco_prescriptive_plan.csv`

Contiene solo clientes con `Churn Value = 0` en el corte. Se unen variables del archivo segmentado y del archivo OOF por `CustomerID`; se conservan atributos originales y los segmentos descriptivos ya definidos. El orden de cuadrantes y la capacidad son reglas de negocio, no efectos medidos.

| Variable | Tipo / dominio | Criterio y significado |
|---|---|---|
| `ranking_prioridad` | Entero desde 1 | Orden ascendente por `prioridad_cuadrante`, riesgo OOF descendente y `CustomerID` para desempate. |
| `accion_asignada` | Booleano | Selección del modelo de prioridad estricta dentro de la capacidad base. |
| `seleccion_hibrida` | Booleano | Selección que prioriza alto valor y alto riesgo y completa cupos por riesgo × CLTV. |
| `seleccion_mayor_riesgo` | Booleano | Selección por mayor probabilidad OOF. |
| `seleccion_riesgo_cltv` | Booleano | Selección por mayor producto de probabilidad OOF y CLTV. |
| `capacidad_escenario` | Entero | Capacidad máxima configurada; 500 en el escenario base documentado. |
| `segmento_valor_riesgo_oof` | Cuatro etiquetas | Cruce de `valor_alto_oof` y `riesgo_alto_oof`; no equivale a `value_risk_segment` de fase 2. |
| `prioridad_cuadrante` | Entero 1–4 | 1: alto valor/alto riesgo; 2: alto valor/menor riesgo; 3: menor valor/alto riesgo; 4: menor valor/menor riesgo. |
| `estrategia_segmento` | Texto | Estrategia general de retención, experiencia, diagnóstico o investigación de crecimiento. |
| `accion_candidata` | Texto | Acción sugerida por reglas del perfil; no indica oferta realizada ni efecto comprobado. |
| `motivo_recomendacion` | Texto | Características que activaron la regla de acción. |
| `oportunidad_crecimiento` | Booleano | Verdadero para menor valor/menor riesgo; indica candidatos a investigar, no propensión de compra. |
| `valor_alto_oof` | Booleano | CLTV mayor o igual a la mediana de clientes activos. |
| `riesgo_alto_oof` | Booleano | Probabilidad OOF mayor o igual al umbral F1 seleccionado en train. |
| `umbral_valor_cltv` | Decimal | Mediana de CLTV en clientes activos; 4,620 en esta ejecución. |
| `umbral_riesgo_oof` | Decimal | Umbral F1 importado desde `threshold_cv_f1`; 0.31 en esta ejecución. |
| `riesgo_por_cltv` | Decimal | `churn_probability_oof × CLTV`; exposición ponderada ilustrativa, no ingreso o utilidad realizada. |

El plan también conserva `churn_probability_oof`, `CLTV`, `score_method`, `tenure_group`, `risk_segment`, `value_risk_segment`, `Contract`, `Tenure Months`, `Monthly Charges`, `Internet Service`, `Online Security`, `Tech Support` y `Payment Method`, definidos arriba.

## Uso e interpretación

- El corte transversal no permite evaluar estacionalidad ni validar un horizonte futuro de churn. La supervivencia por tenure es exploratoria y depende de supuestos sobre duración y censura.
- Las importancias predictivas y asociaciones no prueban causas. No existe en el archivo evidencia de efectividad causal de las acciones, costos de campaña o aceptación de ofertas.
- Las variables y porcentajes son datos de una muestra ficticia; antes de cualquier uso con datos reales se requieren controles de privacidad, revisión de sesgos, validación temporal y un piloto controlado.
- Fuente y condiciones conocidas: [documentación de la muestra](https://community.ibm.com/community/user/blogs/steven-macko/2019/07/11/telco-customer-churn-1113), [directorio de descarga](https://public.dhe.ibm.com/software/data/sw-library/cognos/mobile/C11/data/).