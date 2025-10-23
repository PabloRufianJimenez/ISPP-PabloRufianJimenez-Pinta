# Cost Analysis
### Proyecto: Pinta
### Entregable: Preparing for Project Launch

## Descripción 
En este documento se hace una estimación del coste de desarrollo total del proyecto Pinta. <!--Su estimación se basará en nº de lineas de código (LoC) aportadas al repositorio a lo largo de su historia y en mi razón de LoC por horas trabajando en el proyecto-->. Además, se explicará el modelo de negocio y se estimará un precio de venta competitivo y en base a este, un estudio de rentabilidad.

## Estimación de coste de desarrollo

El proyecto Pinta fue lanzado en 2010 y desde entonces se han realizado más de 4000 commits. En el apartado de [`Code Frequency`](https://github.com/PintaProject/Pinta/graphs/code-frequency) de la pestaña `Insights` del repositorio podemos obtener el nº de lineas de código (LoCs) que han sido añadidas y eliminadas a lo largo de todos sus commits.

![](/imagenes/code_frequency.png)

Para nuestro caso, usaremos el nº total de LoCs añadidas para estimar el coste total de desarrollo. Sumando nos da un total de **1.415.152** LoCs añadidas.

En mi caso, entre el Sprint 1 y 2 her añadido 448 LoCs y he trabajado unas 42 horas en total; lo que nos da una razón de aproximadamente 10 LoCs por hora. No obstante, un programador@ con más experiencia en este proyecto y que conozca bien el código podría ser más eficiente; por lo que estimamos que, de media, un programador@ sería hasta del doble de eficiente, unas 20 LoCs por hora.

Dividiendo el total de LoCs por la razón de LoCs por hora, nos da una estimación de **70.000** horas de trabajo aproximadamente. En España, el sueldo medio de un programador@ de C# es de 30€/hora. Así pues, el proyecto desde que se lanzó, habría tenido un coste total estimado de **2.100.000€** . Eso serían de media unos **140.000€**/año.

## Modelo de negocio

Pinta se ofrece como una alternativa más sencilla a los programas de edición de imágenes más complejos, como Photoshop, que suelen tener un modelo basado en suscripciones con actualizaciones frecuentes. Bajo esta filosofía de simplicidad y accesibilidad, Pinta seguirá un modelo de licencia perpetua. 

Con este modelo, el usuario hace un pago único inicial por una licencia de uso para una versión del software. Las actualizaciones de versiones menores son gratuitas, pero las actualizaciones a versiones mayores (que cambien el número más a la izquierda del versionado) requerirán comprar una nueva licencia; es decir, se paga por cada versión mayor.

Comparando entre alternativas en tiendas de software, como la Microsoft Store, hemos estimado que un precio de venta competitivo serían **15€**.

## Rentabilidad

Al ser Pinta un producto que no se basa en ningún servicio web, los costes de mantenimientos fuera del desarrollo son muy bajos. Los gastos de mantenimiento vendrían del mantenimiento de la página y del marketing en redes sociales. El coste de mantenimiento serían de **660€**/año

Estimamos que el ciclo de desarrollo de una nueva versión mayor dura 3 años. El coste de desarrollo de cada ciclo **420.000€** más el coste de mantenimiento de **2.000€**. 

Estimamos que en ese tiempo de 3 años se habrán vendido unas **50.000** copias, dándonos **750.000€** de ingresos. El balance total al final de ciclo serían **330.000€**.

![](/imagenes/balance.png)

## Autores:
### Escritor: Pablo Rufián Jiménez