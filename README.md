::: {align="center"}
Proyecto 02
Ficha de consumo de vehículos
Análisis exploratorio de datos · Python
Una mirada descriptiva al rendimiento, el peso y las características
mecánicas de distintos vehículos.
:::
---
01 · El proyecto
Este proyecto desarrolla un análisis exploratorio de un conjunto de
datos de vehículos basado en `mtcars`. A través de Python se estudian
variables relacionadas con el rendimiento de combustible, el peso y
diferentes características mecánicas y de equipamiento.
> **Objetivo**
>
> ¿Cómo se distribuye el rendimiento de combustible y qué diferencias
> existen entre medidas y códigos de equipamiento?
El trabajo tiene un enfoque descriptivo: busca identificar patrones y
resumir la información disponible, no emitir recomendaciones de compra
sin contexto adicional.
02 · Qué encontrarás
---
Archivo                             Descripción
---
`notebook_eda.ipynb`                Notebook principal con el análisis,
los cálculos, las visualizaciones y
las interpretaciones.
`datos/datos.csv`                   Conjunto de datos utilizado en el
análisis.
`CHECKLIST_INICIAL.md`              Lista de comprobación inicial del
ejercicio.
`UNIDAD_DIDACTICA.md`               Material didáctico de referencia.
`PISTAS.md`                         Pistas y orientaciones para
desarrollar la actividad.
03 · Herramientas
Tecnología       Uso en el proyecto
---
Python       Lenguaje utilizado para desarrollar el análisis.
pandas       Carga, inspección y manipulación de los datos.
NumPy        Operaciones y apoyo al análisis numérico.
Matplotlib   Representación gráfica de los resultados.
04 · Puesta en marcha
Requisitos
Necesitas Python y un entorno compatible con notebooks, como Jupyter
Notebook, JupyterLab o Visual Studio Code.
Instalación
Instala las bibliotecas utilizadas desde una terminal:
``` bash
pip install pandas numpy matplotlib
```
Ejecución
Descarga o clona el repositorio manteniendo su estructura de
carpetas.
Abre `notebook_eda.ipynb` en tu entorno de trabajo.
Ejecuta las celdas en orden.
> **Importante:** el notebook carga los datos desde `datos/datos.csv`.
> Mantén esa ruta relativa y la estructura de carpetas para evitar
> errores de lectura.
05 · Recorrido del análisis
El notebook se organiza en ocho etapas que llevan desde la definición
del problema hasta la interpretación de los resultados.
---
                   Etapa                   Contenido
---
                   **01**                  **Problema y unidad de
                                           observación** · Identificación
                                           de la unidad analizada y del
                                           posible destinatario de la
                                           ficha.

                   **02**                  **Inspección y calidad** ·
                                           Revisión de variables,
                                           unidades, valores ausentes,
                                           duplicados y estadísticas
                                           descriptivas.

                   **03**                  **Escalas NOIR** ·
                                           Clasificación de las variables
                                           en nominales, ordinales, de
                                           intervalo y de razón.

                   **04**                  **Análisis de categorías** ·
                                           Estudio de las transmisiones
                                           automáticas y manuales
                                           mediante frecuencias y un
                                           gráfico circular.

                   **05**                  **Tendencia central** ·
                                           Cálculo e interpretación de la
                                           media y la mediana de `mpg` y
                                           `wt`.

                   **06**                  **Dispersión y
                                           singularidades** · Análisis
                                           del rango, la varianza, la
                                           desviación típica y el rango
                                           intercuartílico;
                                           identificación de posibles
                                           valores atípicos.

                   **07**                  **Gráficos univariantes** ·
                                           Representación de cilindros,
                                           rendimiento de combustible y
                                           peso mediante distintos
                                           gráficos.

                   **08**                  **Conclusión de negocio** ·
                                           Síntesis de los hallazgos y de
                                           las limitaciones de los datos
                                           para tomar decisiones de
                                           compra.
---
06 · Diccionario de variables
El conjunto de datos contiene doce variables. Esta tabla resume qué
representa cada una.
---
Variable                            Descripción
---
`name`                              Nombre o modelo del vehículo.
`mpg`                               Rendimiento de combustible, en
millas por galón.
`cyl`                               Número de cilindros del motor.
`disp`                              Cilindrada del motor, en pulgadas
cúbicas.
`hp`                                Potencia del motor, en caballos de
fuerza.
`drat`                              Relación de transmisión del eje
trasero.
`wt`                                Peso del vehículo, en miles de
libras.
`qsec`                              Tiempo empleado en recorrer un
cuarto de milla, en segundos.
`vs`                                Tipo de motor: 0 para motor en V y
1 para motor recto.
`am`                                Tipo de transmisión: 0 automática y
1 manual.
`gear`                              Número de marchas.
`carb`                              Número de carburadores.
07 · Visualizaciones
A lo largo del análisis se utilizan gráficos para facilitar la lectura
de los datos:
Gráfico de barras: frecuencia de vehículos según el número de
cilindros.
Histograma: distribución del rendimiento de combustible (`mpg`).
Diagrama de caja (boxplot): distribución del peso (`wt`).
Gráfico circular: proporción de transmisiones automáticas y
manuales.
08 · Alcance y limitaciones
Este trabajo ofrece una descripción de la muestra disponible. La
ausencia de valores nulos o de registros duplicados en el archivo no
garantiza que los datos representen a todos los vehículos ni al mercado
actual.
Los resultados tampoco son suficientes, por sí solos, para recomendar
una compra. Para ello haría falta incorporar información como:
Precio y kilometraje.
Estado mecánico.
Costes de mantenimiento.
Uso previsto del vehículo y necesidades del conductor.
Por último, las diferencias y relaciones observadas en el análisis deben
interpretarse con cautela: una asociación entre variables no demuestra
necesariamente una relación causal.
---
::: {align="center"}
Proyecto de análisis exploratorio de datos
:::subirlo a su cuenta.
