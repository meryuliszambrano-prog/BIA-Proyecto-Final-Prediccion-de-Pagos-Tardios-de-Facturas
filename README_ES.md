# Proyecto Final – Predicción de Pagos Tardíos de Facturas (Cuentas por Cobrar)

*English version: see [README.md](README.md)*

**Curso:** Introducción a la IA – Diploma en Business Intelligence Analyst (BIA), Willis College
**Estudiante:** Meryulis Zambrano
**Fecha:** diciembre de 2026

## Descripción del proyecto

Los pagos tardíos de los clientes afectan el flujo de caja y hacen más difícil la cobranza. Este proyecto construye una aplicación completa de machine learning que predice, **el mismo día en que se emite una factura**, si se pagará tarde. Un equipo de cuentas por cobrar puede usarla para priorizar sus llamadas de cobranza antes de la fecha de vencimiento.

**Tipo de problema:** aprendizaje supervisado – clasificación binaria (`Late`: 1 = pagada después del vencimiento, 0 = pagada a tiempo), más segmentación de clientes no supervisada con K-Means.

## Conjunto de datos

**Conjunto de datos de muestra de IBM "Accounts Receivable"**: `WA_Fn-UseC_-Accounts-Receivable.csv`, disponible en Kaggle (*Finance Factoring – IBM Late Payment Histories*).
2,466 facturas · 100 clientes · 5 países · enero de 2012 – diciembre de 2013 · el 36% de las facturas se pagó tarde.

| Columna | Uso |
|---|---|
| `countryCode`, `InvoiceAmount`, `Disputed`, `PaperlessBill`, `InvoiceDate` | Variables de entrada del modelo |
| `customerID` | Se usa para construir el historial de pago de cada cliente |
| `SettledDate`, `DaysToSettle`, `DaysLate` | Solo resultado (se conocen después del pago): se usan para crear la variable objetivo y el historial, nunca como entradas directas |

## Contenido del repositorio

| Archivo | Descripción |
|---|---|
| `Final_Project_Late_Payment_Prediction.ipynb` | Notebook completo en inglés (Google Colab) |
| `Final_Project_Late_Payment_Prediction.pdf` | Notebook en inglés exportado a PDF |
| `Proyecto_Final_Prediccion_Pagos_Tardios.ipynb` | Notebook completo en español |
| `Proyecto_Final_Prediccion_Pagos_Tardios.pdf` | Notebook en español exportado a PDF |
| `Final_Project_Report.pdf` / `Reporte_Proyecto_Final.pdf` | Reporte final en inglés y en español |
| `WA_Fn-UseC_-Accounts-Receivable.csv` | Conjunto de datos |
| `README.md` / `README_ES.md` | Este archivo, en inglés y en español |

## Metodología

1. **Definición del problema:** problema de negocio, tipo de problema de ML y métricas de éxito (recall, precisión, F1, ROC-AUC).
2. **Preprocesamiento y exploración:** conversión de fechas, revisiones de consistencia, análisis de atípicos (IQR), control de fuga de datos y análisis exploratorio con gráficos de barras y un mapa de calor de correlaciones.
3. **Ingeniería de variables:** historial de pago del cliente construido **solo con facturas pagadas antes de cada factura** (tasa de atraso previa, promedio de días de atraso, tasa de disputas, facturas abiertas), indicadores binarios, mes de la factura y codificación one-hot del país.
4. **División por tiempo:** entrenamiento con ene 2012 – jun 2013 y prueba con jul – dic 2013 (el "futuro").
5. **Modelos:** regresión logística, Random Forest y Gradient Boosting frente a dos líneas base; validación cruzada de series de tiempo con 5 particiones; segmentación de clientes con K-Means.
6. **Optimización:** Grid Search (regresión logística con **regularización L1/L2**, Gradient Boosting), Randomized Search (Random Forest), selección de variables por importancia de permutación y análisis del umbral de decisión.
7. **Despliegue:** modelo guardado y recargado con `joblib`, función `predict_invoice()`, **formulario interactivo con `ipywidgets`** en Colab y una lista de prioridades por lotes para los cobradores.

## Resultados

| Modelo (prueba, jul–dic 2013) | Exactitud | Precisión (tardía) | Recall (tardía) | F1 (tardía) | ROC-AUC |
|---|---|---|---|---|---|
| Línea base: disputada = tardía | 0.744 | 0.557 | 0.450 | 0.498 | 0.655 |
| Random Forest (ajustado) | 0.830 | 0.653 | 0.848 | 0.738 | 0.899 |
| Gradient Boosting (ajustado) | 0.840 | 0.690 | 0.781 | 0.733 | 0.906 |
| **Final: regresión logística (L1, 5 variables)** | **0.85** | **0.69** | **0.85** | **0.76** | **0.916** |

- El modelo final detectó **128 de las 151 facturas tardías** del periodo de prueba.
- Si el equipo se enfoca en las facturas de riesgo ALTO y MEDIO (38% del total), alcanza el **87% de las facturas tardías**.

## Hallazgos clave

- **El comportamiento pasado es el mejor predictor:** las variables de historial subieron el ROC-AUC de aproximadamente 0.71 a 0.92.
- **Las disputas retrasan el pago:** el 68% de las facturas disputadas se pagó tarde, frente al 26% de las no disputadas.
- **La facturación electrónica ayuda:** 28% de atraso frente a 43% en papel.
- **Tres segmentos de clientes:** 37 pagadores tardíos crónicos y 63 clientes mayormente puntuales (con factura en papel o electrónica).

## Cómo ejecutarlo

1. Abre `Proyecto_Final_Prediccion_Pagos_Tardios.ipynb` (o la versión en inglés) en **Google Colab**.
2. Sube `WA_Fn-UseC_-Accounts-Receivable.csv` con el panel de Archivos (ícono de carpeta a la izquierda).
3. Haz clic en **Entorno de ejecución → Ejecutar todas** (*Runtime → Run all*).
4. Ve a la **Sección 5.3**, elige un cliente y los datos de la factura en el formulario, y haz clic en **Predecir**.

Bibliotecas (todas preinstaladas en Colab): `pandas`, `numpy`, `matplotlib`, `seaborn`, `scikit-learn`, `joblib`, `ipywidgets`.

## Herramientas

Python · Google Colab · pandas · NumPy · scikit-learn · matplotlib · seaborn · ipywidgets · joblib · GitHub

## Uso de IA

Se utilizaron herramientas de IA (Claude) como apoyo en el desarrollo y la revisión del código, las visualizaciones y la redacción del reporte.
