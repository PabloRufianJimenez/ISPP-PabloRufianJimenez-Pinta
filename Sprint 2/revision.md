# Software Reviewer's Guidelines
### Proyecto: Pinta
### Entregable: Sprint 2

## Descripción 
En este documento, se redactarán las instrucciones de como probar las funcionalidades implementadas. Además, se incluirán los enlaces a la  _pull request_ respectiva a cada sprint en el repositorio original.

## Instalación
<!--A fecha de la escritura de este documento, las nuevas funcionalidades todavía no han sido publicadas en una release. Por tanto, habrá que clonar el repositorio para probar el software.

Preferiblemente clone nuestro fork en vez del repositorio oficial.
https://github.com/PabloRufianJimenez/Pinta.-->
Siga las instrucciones del **readme.md** para compilar y ejecutar el programa en su respectivo sistema operativo.

## Sprint 1

https://github.com/PintaProject/Pinta/pull/1725

Abra el programa (opcionalmente, abra una imagen de su dispositivo con el icono de la carpeta en la esquina arriba-izquierda). Seleccione la herramienta de lasso con este icono:  ![](/imagenes/tool-select-lasso-symbolic.svg). En la barra de arriba, cambie la opción `Lasso Mode` por el modo `Polygon`. Le deberá de aparecer este icono: ![](/imagenes/tool-select-lasso-polygon-symbolic.svg).

Ahora haga clic izquierdo en distintos puntos de la imagen, verá como se irá formando un polígono a partir de los puntos donde haya hecho. También puede mantener pulsado el clic izquierdo para mover el punto antes de colocarlo.  Pulsando la tecla Retroceder (*Backspace*) puede deshacer los últimos puntos. Para finalizar presione la tecla *Enter*.

Se habrá seleccionado la región definida por el polígono. Si ahora elige otra herramienta como el pincel, verá que solo puede pintar dentro de la selección.

## Sprint 2

https://github.com/PintaProject/Pinta/pull/1773

Seleccione la herramienta de gradiente con este icono: 
![](/imagenes/tool-gradient-symbolic.svg) (opcionalmente, también cambie los colores en la barra inferior izquierda). Haga clic izquierdo o derecha en cualquier punto de la imagen y manteniendo el clic, arrastre el ratón a otro punto. Se habrá dibujado un gradiente (si aún conserva la selección del aparatado anterior, se habrá dibujado dentro de esta).

También aparecerán dos puntos de control. Si ahora hace clic sobre uno de ellos y lo arrastra, moverá el punto de control y cambiará el gradiente.  Este cambio se puede revertir con Ctrl+Z. Para finalizar presione la tecla *Enter*.

## Autores:
### Escritor: Pablo Rufián Jiménez