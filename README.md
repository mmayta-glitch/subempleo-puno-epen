# Clasificación del subempleo en Puno · EPEN 2022–2025

**Mark Jhusbel Mayta Atamari** · Ingeniería de Sistemas · Universidad Nacional del Altiplano, Puno

Material computacional de tesis. Se estudia si veinte características socioeconómicas y laborales permiten identificar subempleo en viviendas ajenas al entrenamiento. La etiqueta reconstruye dos componentes, horas e ingresos. Las cifras se refieren a registros de ocupados residentes y no equivalen a una tasa oficial del INEI.

## Reproducir el análisis

1. Obtén los archivos anuales de la [Encuesta Permanente de Empleo Nacional del INEI](https://proyectos.inei.gob.pe/microdatos/) para 2022, 2023, 2024 y 2025. Se necesitan cuatro CSV de Puno (CCDD 21), con todos los miembros, incluidos menores y no ocupados para los agregados del hogar. Conserva los códigos como texto y los nombres originales de las variables. Incluye EPEN, Puno y el año en cada nombre. El conjunto de partida tuvo 12 133, 15 865, 19 846 y 18 264 filas, respectivamente.
2. Abre los archivos de [notebooks](notebooks/) en Google Colab, con la misma cuenta de Drive. Ejecuta uno por vez en el orden de la tabla. En 00 deja RAPIDO=False. Coloca los CSV en Mi unidad/Tesis_Subempleo_Puno/datos o súbelos cuando el cuaderno los solicite. ORIGEN='subir' permite renovar una selección anterior.
3. Espera el mensaje de etapa completada. Si la conexión se interrumpe, repite el mismo cuaderno. Se verifican las fuentes y las particiones guardadas en Tesis_Subempleo_Puno/EPEN_v6_1. Si cambias el código o las fuentes, aumenta REVISION y repite desde 00. Consulta [entorno.txt](entorno.txt) para contrastar las versiones.
4. Conserva en privado las bases, los archivos de progreso, los modelos y las predicciones por fila. Las tablas públicas son agregadas. Los cuadernos se distribuyen sin salidas de sesión. No subas a GitHub copias ejecutadas con rutas privadas, datos por persona o credenciales.

| Paso | Cuaderno | Evidencia |
|---|---|---|
| 00 | [Base y exploración](notebooks/00_EDA_EPEN_Puno.ipynb) | [Población, pesos y diccionario](resultados/00_EDA/) |
| 01 | [Factores](notebooks/01_OE1_Factores_Puno.ipynb) | [Asociaciones, regresión y permutaciones](resultados/01_OE1/) |
| 02 | [Indicador](notebooks/02_OE2_Indicador_Puno.ipynb) | [Cobertura y sensibilidad](resultados/02_OE2/) |
| 03 | [Modelos](notebooks/03_OE3_Modelos_Puno.ipynb) | [Validación, contrastes y calibración](resultados/03_OE3/) |

## Lectura de resultados

De 29 097 registros elegibles, 29 096 recibieron etiqueta y 11 271 fueron positivos. La cobertura fue 99,9966 % aunque el resumen automático redondea a 100,00 %. Los 59 pesos ausentes se excluyeron de las estimaciones ponderadas. Trece factores cumplieron el criterio de asociación y estabilidad predictiva.

| Modelo | AP media en diez particiones | AP en 2025 |
|---|---:|---:|
| Referencia constante | 0,3874 | 0,3533 |
| Regresión logística | 0,5955 | 0,5737 |
| Random Forest | 0,6161 | 0,5933 |
| XGBoost | 0,6168 | 0,5832 |

La precisión promedio (AP) se calcula con average_precision_score, incluida la columna PR-AUC de algunos CSV. Las particiones agrupan viviendas. El intervalo pareado de la diferencia entre XGBoost y Random Forest contiene cero en validación cruzada. La selección con 2022–2024 también eligió XGBoost. Random Forest registró la mayor AP en la evaluación retrospectiva de 2025. El indicador es sensible al tratamiento de familiares no remunerados. Los modelos se desarrollaron con fines de investigación y sus resultados no identifican causas.

Para citar la versión consultada, registra la URL del repositorio y su identificador de commit. Los microdatos corresponden al INEI.
