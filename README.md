# ConnectaTel | Análisis exploratorio y segmentación de clientes

## 1. Objetivo del proyecto

El siguiente tiene como propósito analizar el comportamiento de los clientes de ConnectaTel mediante técnicas de análisis exploratorio de datos (EDA) en concordancia con los conocimientos previamente adquiridos en el sprint 5 y 7, donde accionamos actividades de limpieza y segmentación, con el fin de identificar patrones de consumo de llamadas y mensajes, detectar valores atípicos y generar recomendaciones comerciales para mejorar la oferta de planes. El proyecto proporciona una metodología reproducible para transformar registros de telecomunicaciones en perfiles de clientes útiles para la toma de decisiones. La segmentación y el análisis de consumo permiten plantear estrategias de personalización, retención y migración de planes, sujetas a validación con indicadores comerciales y de rentabilidad.

## 2. Datasets utilizados

| Dataset (DataFrame) | Descripción | Variables principales |

En la primera parte utilizamos los Datasets `users` y `usage`:
| `users` | Información demográfica y comercial de los usuarios. | `user_id`, `age`, `plan` |
| `usage` | Registros históricos de uso de los servicios de telecomunicaciones. | `user_id`, `type`, duración de las llamadas |

Lo siguiente es usar como clave común entre los datasets  `users` y `usage` es `user_id` para crear `usage_agg`. Los registros de uso se agregan en `usage_agg` y se combinan con `users` para crear `user_profile`, la tabla de trabajo a nivel de cliente.

Por ultimo y no menos importante resaltar que el archivo trabajado tiene como nombre S7 Version-Estudiante-Project-ConnectaTel.ipynb

## 3. Etapas del análisis

1. **Carga y exploración inicial:** revisión de dimensiones, columnas, tipos de datos y estadísticas descriptivas mediante `describe()`.
2. **Calidad y limpieza:** identificación de valores nulos y sentinel; tratamiento de `-999` en `age` utilizando la mediana de las edades válidas y revisión de tipos de datos.
3. **Agregación por usuario:** creación de indicadores de llamadas y mensajes, agrupación con `groupby()` y cálculo de `cant_mensajes`, `cant_llamadas` y `cant_minutos_llamada`.
4. **Integración:** combinación de usuarios y métricas agregadas mediante `merge()` con unión izquierda (`left`).
5. **Análisis exploratorio:** histogramas de edad y consumo, diferenciados por plan mediante `hue='plan'`.
6. **Detección de outliers:** boxplots y método del rango intercuartílico (IQR), utilizando límites de 1.5 veces el IQR.
7. **Segmentación:** clasificación de clientes por edad y nivel de uso mediante funciones con `if`, `elif`, `else` y `apply()`; visualización con gráficos de barras (`countplot`).
8. **Insights ejecutivos:** interpretación de resultados y formulación de recomendaciones para stakeholders.

### Criterios de segmentación

| Dimensión | Segmento | Regla |

| Edad | Joven | Edad menor de 30 años |

| Edad | Adulto | Edad desde 30 y menor de 60 años |

| Edad | Adulto Mayor | Edad igual o superior a 60 años | 

| Uso | Bajo uso | Menos de 5 llamadas y menos de 5 mensajes |

| Uso | Uso medio | Menos de 10 llamadas y menos de 10 mensajes, excluyendo bajo uso |

| Uso | Alto uso | 10 o más llamadas o mensajes |

## 4. Principales resultados

Las estadísticas descriptivas compartidas incluyen 3.999 registros válidos para cada métrica de consumo.

| Variable | Media | Mediana | Límite superior IQR | Máximo |

| Mensajes | 5,52 | 5 | 11,50 | 17 |

| Llamadas | 4,48 | 4 | 10,50 | 15 |

| Minutos de llamadas | 23,32 | 19,78 | 61,86 | 155,69 |

Se identificaron outliers superiores en las tres variables. Se recomienda conservar los registros que correspondan a consumos reales, previa revisión de su calidad, especialmente en la duración de llamadas.

Las oportunidades comerciales incluyen planes económicos para clientes de bajo uso, paquetes flexibles para usuarios de uso medio y ofertas de mayor capacidad para clientes de alto uso. Estas propuestas deben validarse con datos de ingresos, costos y preferencias de los clientes.

La cantidad y proporción exactas de usuarios por segmento, así como los porcentajes originales de valores faltantes y sentinel, deben calcularse a partir de los datos correspondientes; no se dispone de esos resultados en este README.

## 5. Tecnologías y requisitos

- Python 3
- Pandas: limpieza, transformación y agregación de datos.
- NumPy: operaciones numéricas, si el notebook lo requiere.
- Matplotlib y Seaborn: visualización de datos.
- Jupyter Notebook o Google Colab: ejecución interactiva.

Para un entorno local, instalar las dependencias principales:

```bash
pip install pandas numpy matplotlib seaborn notebook
```

## 6. Cómo ejecutar el notebook

### Opción A: Google Colab (recomendada)

1. Acceder a [Google Colab](https://colab.research.google.com/).
2. Seleccionar **Archivo > Subir notebook** y cargar el archivo `.ipynb` del proyecto.
3. Subir los datasets originales desde el panel **Archivos** de Colab o acceder a ellos desde Google Drive.
4. Revisar las rutas de carga de los archivos en las primeras celdas del notebook y ajustarlas según su ubicación.
5. Seleccionar **Entorno de ejecución > Ejecutar todas** para reproducir el análisis, o ejecutar las celdas secuencialmente con `Shift + Enter`.
6. Verificar las tablas, gráficos y resultados generados.

### Opción B: Jupyter Notebook local

1. Descargar el notebook y los datasets originales en una carpeta de trabajo.
2. Instalar las dependencias indicadas en la sección anterior.
3. Abrir una terminal en la carpeta del proyecto y ejecutar:

```bash
jupyter notebook
```

4. Abrir el archivo `.ipynb`, ajustar las rutas de los datasets si es necesario y ejecutar todas las celdas en orden.

## 7. Guía breve de reproducción

- Conservar una copia de los datasets originales sin modificaciones para cuantificar los problemas de calidad antes de limpiar los datos.
- Ejecutar primero las celdas de importación, carga y limpieza; comprobar que `age` sea numérica y que los valores sentinel no afecten el cálculo de la mediana.
- Ejecutar la agregación y la integración para reconstruir `user_profile`. Revisar los valores nulos tras la unión; asignar cero al consumo únicamente si la ausencia de registros significa ausencia real de actividad.
- Generar los histogramas y boxplots, calcular los límites IQR y validar los valores extremos antes de decidir su tratamiento.
- Ejecutar las funciones de segmentación y verificar que no se clasifiquen valores faltantes como alto uso o adulto mayor por error.
- Reproducir los gráficos de segmentación y calcular las frecuencias y porcentajes mediante `value_counts()`; cruzar edad, consumo y plan para sustentar los insights.
- Comparar los resultados con las estadísticas de referencia de la sección 4. Las diferencias pueden depender de la versión de los datos y de las decisiones de limpieza.
