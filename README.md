# Pronóstico de Ventas y Analisis de Datos del SuperMercados El Valle

Mi proyecto esta orientado a generar valor agregado en la toma de decisiones comerciales y de abastecimiento mediante procesos ETL automatizados, analisis exploratorio de datos (EDA) y un modelado predictivo de series de tiempo.

## Problema de Negocio
El SuperMercados El Valle cuenta con registros historicos de ventas de los años (2023–2025) distribuidos en varias sucursales con inconsistencias de captura y la gerencia quiere depurar esa informacion y proyectar los ingresos mensuales para el primer semestre de 2026 con el fin de optimizar la compra de inventario, prevenir quiebres de stock y priorizar recursos por sucursal.

## Estructura del Repositorio
La carpeta data/: Contiene el dataset original (`supermercado_ventas_raw_2023_2025.csv`), el dataset depurado tras el proceso ETL (`datos_limpios_etl.csv`) y las proyecciones generadas (`pronostico_ventas_2026.csv`).
La carpta notebooks/: Contiene el cuaderno jupyter (`Proyecto_Supermercado_CD2.ipynb`) con el flujo completo de ETL, EDA, entrenamiento, validacion y pronostico.
La carpeta dashboard/: Contiene las visualizaciones exportadas (`grafica_eda_sucursales_deptos.png`, `grafica_proyeccion_2026.png`) y el tablero interactivo.

## Metodologia y resultados Clave
1.Proceso ETL: Depuracion de 10,853 registros originales, eliminando 160 duplicados, estandarizando nombres de sucursales/departamentos y corrigiendo valores nulos o atípicos, consolidando 10,383 transacciones limpias.
2.Analisis Exploratorio (EDA):
Ticket promedio historico: L 1,986.56 (utilidad bruta media de L 515.90).
   * Sucursales lideres: SPS Norte y **SPS Centro concentran la mayor facturacion.
   * Departamento principal: Abarrotes y Granos, seguido por Lacteos y embutidos.
3.Modelado Predictivo (Series de Tiempo):Se evaluaron dos modelos sobre los ultimos 6 meses de 2025:
   SARIMA (Ganador):MAE = L 36,291.62 | RMSE = L 41,414.13 | MAPE = 4.82 % (95.18 % de precision).
   Holt-Winters:MAE = L 47,661.33 | RMSE = L 52,718.50 | MAPE = 7.03 %.

## Tecnologias Utilizadas
Lenguaje: Python 3.15
Librerias:Pandas, NumPy, Statsmodels, Scikit-learn, Matplotlib
Visualización:Power BI Desktop / Matplotlib