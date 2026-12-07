# Proyecto 02 · Ficha de consumo de vehículos

Análisis exploratorio de un conjunto de datos de vehículos basado en
`mtcars`. El proyecto utiliza Python, pandas, NumPy y Matplotlib para
describir el rendimiento de combustible, el peso y distintas
características mecánicas y de equipamiento.

## Objetivo

Responder a la pregunta:

> ¿Cómo se distribuye el rendimiento de combustible y qué diferencias
> existen entre medidas y códigos de equipamiento?

El análisis tiene un enfoque descriptivo. Permite observar patrones y
diferencias dentro de la muestra, pero no pretende recomendar la compra
de un vehículo sin información adicional.

## Contenido del proyecto

-   `notebook_eda.ipynb`: notebook con el análisis exploratorio y las
    interpretaciones.
-   `datos/datos.csv`: conjunto de datos utilizado por el notebook.
-   `CHECKLIST_INICIAL.md`, `UNIDAD_DIDACTICA.md` y `PISTAS.md`:
    materiales de apoyo del ejercicio.

## Tecnologías utilizadas

-   **Python**
-   **pandas**: carga, inspección y análisis de los datos.
-   **NumPy**: biblioteca de apoyo para el análisis numérico.
-   **Matplotlib**: elaboración de gráficos.

## Cómo ejecutar el proyecto

1.  Clona o descarga el repositorio conservando la estructura de
    carpetas.

2.  Instala las dependencias:

    ``` bash
    pip install pandas numpy matplotlib
    ```

3.  Abre `notebook_eda.ipynb` con Jupyter Notebook, JupyterLab o Visual
    Studio Code.

4.  Ejecuta las celdas en orden. El notebook carga los datos desde
    `datos/datos.csv`, por lo que es importante mantener esa ruta
    relativa.

## Etapas del análisis

1.  **Problema y unidad de observación:** identificación de la unidad
    analizada y del posible destinatario de la ficha.
2.  **Inspección y calidad:** revisión de variables, unidades, valores
    ausentes, duplicados y estadísticas descriptivas.
3.  **Escalas NOIR:** clasificación de las variables según las escalas
    nominal, ordinal, de intervalo y de razón.
4.  **Análisis de categorías:** estudio de los tipos de transmisión
    automática y manual mediante frecuencias y un gráfico circular.
5.  **Tendencia central:** cálculo e interpretación de la media y la
    mediana de `mpg` y `wt`.
6.  **Dispersión y singularidades:** análisis del rango, la varianza, la
    desviación típica y el rango intercuartílico; identificación de
    posibles valores atípicos.
7.  **Gráficos univariantes:** representación de la cantidad de
    cilindros mediante barras, distribución del rendimiento mediante un
    histograma y distribución del peso mediante un diagrama de caja.
8.  **Conclusión de negocio:** resumen de los principales hallazgos y de
    las limitaciones de los datos para tomar decisiones de compra.

## Variables del conjunto de datos

  -----------------------------------------------------------------------
  Variable                            Descripción
  ----------------------------------- -----------------------------------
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
  -----------------------------------------------------------------------

## Gráficos incluidos

-   Frecuencia de vehículos según el número de cilindros.
-   Distribución del rendimiento de combustible (`mpg`).
-   Distribución del peso (`wt`) mediante un boxplot.
-   Proporción de transmisiones automáticas y manuales.

## Alcance y limitaciones

El notebook realiza un análisis descriptivo de la muestra disponible. La
ausencia de valores nulos o de registros duplicados en el archivo no
garantiza por sí sola que los datos representen a todos los vehículos ni
al mercado actual.

Además, los resultados no bastan para recomendar una compra. Para ello
sería necesario disponer, entre otros, del precio, kilometraje, estado
mecánico y costes de mantenimiento, así como conocer el uso previsto del
vehículo. Las relaciones observadas en este análisis tampoco deben
interpretarse automáticamente como relaciones causales.
