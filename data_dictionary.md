# Diccionario de datos — IBM Telco Customer Churn

## Identificación y alcance

| Propiedad | Descripción |
|---|---|
| Fuente | IBM Cognos Analytics, muestra Telco Customer Churn |
| Archivo | `data/raw/Telco_customer_churn.xlsx` |
| Hoja | `Telco_Churn` |
| Tamaño validado | 7,043 filas de clientes × 33 columnas; el rango de Excel es `A1:AG7044`, incluida la fila de encabezados |
| Periodo | Corte de Q3 según la documentación de IBM; el archivo no contiene una columna de fecha por cliente |
| Unidad de observación | Un cliente |

Los dominios categóricos se describen según la documentación de IBM y los valores observados en la muestra.

## Variables

| N.º | Variable | Tipo recomendado | Dominio / unidad | Significado y uso |
|---:|---|---|---|---|
| 1 | `CustomerID` | Texto | Identificador único por cliente | Clave técnica para identificar y relacionar registros. Se excluye del análisis realizado por principios de anonimización de datos. |
| 2 | `Count` | Entero | 1 por cliente | Medida auxiliar para conteo en reportes. |
| 3 | `Country` | Categórica | País de residencia principal | País asociado al domicilio del cliente en el corte. |
| 4 | `State` | Categórica | Estado/provincia | Estado de residencia |
| 5 | `City` | Categórica | Ciudad | Ciudad de residencia principal. Alta cardinalidad |
| 6 | `Zip Code` | Texto | Código postal | Código postal de residencia. Se mantiene como texto para preservar formato y ceros iniciales. |
| 7 | `Lat Long` | Texto | Par latitud-longitud | Coordenadas combinadas del domicilio principal. Dato geográfico. |
| 8 | `Latitude` | Decimal | Grados de latitud | Latitud del domicilio principal. |
| 9 | `Longitude` | Decimal | Grados de longitud | Longitud del domicilio principal. |
| 10 | `Gender` | Categórica | `Male`, `Female` | Género registrado para el cliente. |
| 11 | `Senior Citizen` | Categórica binaria | `Yes`, `No` | Indica si el cliente es adulto mayor (65 años o más, según IBM). |
| 12 | `Partner` | Categórica binaria | `Yes`, `No` | Indica si el cliente tiene pareja/cónyuge registrado. |
| 13 | `Dependents` | Categórica binaria | `Yes`, `No` | Indica si el cliente tiene personas dependientes en su hogar. |
| 14 | `Tenure Months` | Entero | Meses | Antigüedad del cliente en la empresa al cierre del periodo representado. Usar para tramos de permanencia, no como fecha de alta. |
| 15 | `Phone Service` | Categórica binaria | `Yes`, `No` | Indica suscripción a servicio telefónico residencial. |
| 16 | `Multiple Lines` | Categórica | `Yes`, `No` | Indica si tiene más de una línea telefónica. |
| 17 | `Internet Service` | Categórica | `No`, `DSL`, `Fiber Optic`, `Cable` | Tipo de servicio de internet contratado; `No` indica que no tiene internet. |
| 18 | `Online Security` | Categórica binaria | `Yes`, `No` | Suscripción al servicio adicional de seguridad en línea. |
| 19 | `Online Backup` | Categórica binaria | `Yes`, `No` | Suscripción al servicio adicional de copia de seguridad. |
| 20 | `Device Protection` | Categórica binaria | `Yes`, `No` | Suscripción al plan de protección de dispositivos/equipos. |
| 21 | `Tech Support` | Categórica binaria | `Yes`, `No` | Suscripción al servicio de soporte técnico premium. |
| 22 | `Streaming TV` | Categórica binaria | `Yes`, `No` | Indica uso del servicio de streaming de televisión asociado a internet. |
| 23 | `Streaming Movies` | Categórica binaria | `Yes`, `No` | Indica uso del servicio de streaming de películas asociado a internet. |
| 24 | `Contract` | Categórica | `Month-to-Month`, `One Year`, `Two Year` | Tipo de contrato vigente durante el periodo representado. |
| 25 | `Paperless Billing` | Categórica binaria | `Yes`, `No` | Indica si el cliente eligió facturación electrónica. |
| 26 | `Payment Method` | Categórica | `Bank Withdrawal`, `Credit Card`, `Mailed Check` | Método de pago registrado. |
| 27 | `Monthly Charges` | Decimal | Importe monetario mensual (unidad/moneda no especificada en el archivo) | Cargo mensual total por los servicios del cliente al cierre del periodo. |
| 28 | `Total Charges` | Decimal | Importe monetario acumulado (misma unidad que los cargos) | Cargos acumulados hasta el cierre del periodo. |
| 29 | `Churn Label` | Categórica binaria | `Yes`, `No` | Etiqueta de abandono del periodo representado. Es equivalente a `Churn Value`.|
| 30 | `Churn Value` | Entero binario | `1` = abandonó, `0` = permaneció | Codificación numérica de `Churn Label`; variable objetivo para clasificación. |
| 31 | `Churn Score` | Entero | Escala de riesgo IBM (0–100) | Puntaje de riesgo calculado con IBM SPSS Modeler. |
| 32 | `CLTV` | Numérico | Índice/estimación de valor de vida | Valor de vida estimado mediante fórmulas corporativas y datos existentes, según IBM. |
| 33 | `Churn Reason` | Categórica | Motivos reportados por clientes que abandonaron | Motivo consignado para el churn. |

## Reglas de uso analítico

- **Objetivo de clasificación:** `Churn Value` (o `Churn Label`, pero no ambos como variables independientes).
- **Excluir por fuga de información:** `Churn Label` cuando `Churn Value` es el objetivo, `Churn Reason` y `Churn Score`. `CustomerID` y `Count` tampoco son predictores.
- **CLTV:** reservar para análisis de valor en riesgo y priorización prescriptiva. Para el modelo predictivo, evaluar su procedencia temporal antes de usarlo como predictor; por seguridad, no usarlo para anticipar el mismo churn del que podría depender su cálculo.
- **Ausencias de `Churn Reason`:** esperadas para clientes no churned; no imputarlas como si fueran una categoría de causa.
- **Tiempo:** Q3 es un corte, no una serie histórica. `Tenure Months` permite analizar tramos de antigüedad, no reconstruir altas y bajas mensuales.
- **Prescripción:** costos de ofertas, capacidad operativa y efectividad de retención no están observados. Declararlos como supuestos y variar sus valores en escenarios; no atribuir a la optimización una eficacia causal comprobada.

## Fuentes

- [Directorio de datos de muestra de IBM](https://public.dhe.ibm.com/software/data/sw-library/cognos/mobile/C11/data/)
- [Archivo Telco_customer_churn.xlsx](https://public.dhe.ibm.com/software/data/sw-library/cognos/mobile/C11/data/Telco_customer_churn.xlsx)
- [Descripción de IBM de la muestra Telco Customer Churn](https://community.ibm.com/community/user/blogs/steven-macko/2019/07/11/telco-customer-churn-1113?hlmlt=VT)
