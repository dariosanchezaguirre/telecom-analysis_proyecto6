# telecom-analysis
Version final: Análisis ConnectaTel
Análisis ConnectaTel
Objetivo

Evaluar el comportamiento de los clientes de ConnectaTel (Latinoamérica) con datos hasta 2024: limpiar los datos, perfilar el uso, detectar valores atípicos y segmentar clientes para proponer mejoras de planes y estrategias de retención.

Datasets
plans.csv: 2 planes (Básico, Premium) con precio, minutos, mensajes y GB incluidos y costos extra.
users_latam.csv: 4,000 clientes (edad, ciudad, fecha de registro, plan, fecha de baja).
usage.csv: 40,000 eventos de uso (llamadas y mensajes) de enero a junio de 2024.
Etapas
Carga y exploración de estructura.
Calidad de datos: nulos, sentinels (-999, "?", 120, 1490) y fechas imposibles (2026).
Limpieza: mediana para edad, nulos para ciudad y fechas, verificación MAR de duration/length.
Agregación del uso por usuario y unión con users.
Histogramas y boxplots, outliers con IQR.
Segmentación por uso (grupo_uso) y por edad (grupo_edad).
Análisis ejecutivo y recomendaciones.
Cómo ejecutar
 Abre S7 Version-Estudiante-Project-ConnectaTel_Reuelto_sprint6.ipynb en Google Colab,Github o Jupiter.
Coloca los tres CSV en /datasets/ o en la misma carpeta del notebook (la primera celda detecta la ruta).
Ejecuta Run all.
