# Análisis ConnectaTel

## Objetivo
Evaluar el comportamiento de los clientes de ConnectaTel (Latinoamérica) con datos hasta 2024: limpiar los datos, perfilar el uso, detectar valores atípicos y segmentar clientes para proponer mejoras de planes y estrategias de retención.

## Datasets
- `plans.csv`: 2 planes (Básico, Premium) con precio, minutos, mensajes y GB incluidos y costos extra.
- `users_latam.csv`: 4,000 clientes (edad, ciudad, fecha de registro, plan, fecha de baja).
- `usage.csv`: 40,000 eventos de uso (llamadas y mensajes) de enero a junio de 2024.

## Etapas
1. Carga y exploración de estructura.
2. Calidad de datos: nulos, sentinels (-999, "?", 120, 1490) y fechas imposibles (2026).
3. Limpieza: mediana para edad, nulos para ciudad y fechas, verificación MAR de `duration`/`length`.
4. Agregación del uso por usuario y unión con `users`.
5. Histogramas y boxplots, outliers con IQR.
6. Segmentación por uso (`grupo_uso`) y por edad (`grupo_edad`).
7. Análisis ejecutivo y recomendaciones.

## Cómo ejecutar
1. Abre `S7_ConnectaTel_Resuelto.ipynb` en Google Colab o Jupyter (Python 3, pandas, seaborn, matplotlib).
2. Coloca los tres CSV en `/datasets/` o en la misma carpeta del notebook (la primera celda detecta la ruta).
3. Ejecuta *Run all*.
