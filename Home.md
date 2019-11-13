# Wiki - Documentación para cambios del software tinyUML [Parche de calidad de vida]

Se pide implementaron nuevas funcionalidades al software tinyUML, enfocada en funciones de calidad de vida al software en general.

* Modificar el botón File -> New para la creación de diagramas, de tal manera que cada diagrama nuevo tenga enumeración.
* Implementar un nuevo botón File -> Close All con su propio código para el cierre de todos los diagramas. Además, configurar el comportamiento del mismo.
* Implementar un nueva función para enumeración de las clases, paquetes, componentes y diagramas.
* Implementar una nueva opción para Zoom con el tamaño de 200% para los usuarios con pantallas grandes.
* Implementar el conteo de clases, componentes, paquetes y notas. Denotar el número de componente de su respectiva clase si 
  este lo tiene.
* Implementar la inclusión del objeto “Actor” para el diagrama.

En los archivos, clases, funciones en los cuales se realizaron los siguientes procesos:

* Búsqueda y entendimiento manual del código.
* Buscada asistida con el comando Ctrl+Shift+f.
* Ubicación de funciones relacionadas (go to Declaration y Find Usages)
* Debug.

La información que fue encontrada fue analizada y entendida para la correcta manipulación del código en la agregación de botones y en la implementación de funcionalidades.

![](https://pbs.twimg.com/media/EJOIZrXWkAAR_XR?format=png&name=small)
![](https://pbs.twimg.com/media/EJOIZr4WsAArog8?format=png&name=small)


***


## Análisis de impacto

Ya que las solicitudes que se desean implementar no son de gran complejidad, se intenta que las modificaciones realizadas sean lo más mínimas posibles de modo que el impacto sea el menor a nivel de código.

![](https://pbs.twimg.com/media/EJOJA4PXsAMMiQP?format=png&name=900x900)
![](https://pbs.twimg.com/media/EJOJA4QWwAA0WCq?format=png&name=900x900)


***


## Prefactoring
El primer paso para realizar las modificaciones es la identificación de partes relacionadas del código, para nosotros estas partes fueron:
* Menu File, para la creación de los botones.
* Funciones de eliminación de diagramas.
A continuación se implementan los botones en el menú file, que al ser desplegado mostrará tanto el botón New y el botón Close All. Seguido a esto se implementan las funcionalidades de cada botón.

La implementación de lo anterior es la simple agregación de pocas líneas de código independientes dentro del menú file, por lo cual esto no deberia tener ningun inconveniente en otras partes del código, botones o menús. Y no afecta el código de otras funcionalidades que posee el programa.
* Funciones de re-escalamiento de vistas.
* Función de asignación de características a los módulos.
* Funcion de boton de creacion de modulos.
* Función de botón de creación de actores
A continuación se cambio la función de asignación de características a los módulos para que reciba un parámetro numérico que poner al final del nombre del módulo que este siendo creado. Seguido a esto, modificar las funciones que son intermediarias hasta llegar a la clase donde maneja los módulos creados. Luego se modifica la clase que maneja las módulos creados para que lleve la cuenta de cuántos módulos de cada clase han sido creados, y según esto envíe un número a la función de asignación de características.

Para la creación de actores se requirió de obtener una imagen ícono respectiva que represente al objeto, esta es agregada y validada en las propiedades del programa. Y se crearon las clases respectivas para su implementación.


***


## Postfactoring  
Al actualizar y crear estas nuevas funcionalidades, se tuvo un problema ya que estaba programado, pero no funcionaban las funcionalidades. Por ello, se requiere agregar 3 comandos en el archivo de propiedades tinyuml-captions. Además, para cerrar los diagramas se tuvo el mismo problema que el anterior, donde se cambio el archivo propiedades de tinyuml-captions_de_DE . Además, se tuvo que modificar una función en AppFrame la cual es getCurrentEditor para que tinyUml se pudiera editar en los distintos diagramas agregado después de cerrarlos.  


***


## Anexos - Evidencias de la Implementación

![](https://pbs.twimg.com/media/EJOKMxRW4AASnZf?format=png&name=small)
![](https://pbs.twimg.com/media/EJOKMxYWoAAIBGF?format=png&name=900x900)
![](https://pbs.twimg.com/media/EJOKMxlXsAEBtJC?format=png&name=small)
![](https://pbs.twimg.com/media/EJOKMx0X0AAIgFD?format=png&name=small)

***
