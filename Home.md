Se pide implementaron nuevas funcionalidades al software tinyUML, enfocada en funciones de calidad de vida al software en general.

* Modificar el botón File -> New para la creación de diagramas, de tal manera que cada diagrama nuevo tenga enumeración.
* Implementar un nuevo botón File -> Close All con su propio código para el cierre de todos los diagramas. Además, configurar el comportamiento del mismo.
* Implementar un nueva función para enumeración de las clases, paquetes, componentes y diagramas.
* Implementar una nueva opción para Zoom con el tamaño de 200% para los usuarios con pantallas grandes.

En los archivos, clases, funciones en los cuales se realizaron los siguientes procesos:

* Búsqueda y entendimiento manual del código.
* Buscada asistida con el comando Ctrl+Shift+f.
* Debug.
## Prefactoring
El primer paso para realizar las modificaciones es la identificación de partes relacionadas del código, para nosotros estas partes fueron:
* Menu File, para la creación de los botones.
* Funciones de eliminación de diagramas.
* A continuación se implementan los botones en el menú file, que al ser desplegado mostrará tanto el botón New y el botón Close All. 
Seguido a esto se implementan las funcionalidades de cada botón.

La implementación de lo anterior es la simple agregación de pocas líneas de código independientes dentro del menú file, por lo cual esto no deberia tener ningun inconveniente en otras partes del código, botones o menús. Y no afecta el código de otras funcionalidades que posee el programa.
* Funciones de re-escalamiento de vistas.
* Función de asignación de características a los módulos.
* Funcion de boton de creacion de modulos.
A continuación se cambio la función de asignación de características a los módulos para que reciba un parámetro numérico que poner al final del nombre del módulo que este siendo creado. Seguido a esto, modificar las funciones que son intermediarias hasta llegar a la clase donde maneja los módulos creados. Luego se modifica la clase que maneja las módulos creados para que lleve la cuenta de cuántos módulos de cada clase han sido creados, y según esto envíe un número a la función de asignación de características.

## Postfactoring  
Al actualizar y crear estas nuevas funcionalidades, se tuvo un problema ya que estaba programado, pero no funcionaban las funcionalidades. Por ello, se requiere agregar 3 comandos en el archivo de propiedades tinyuml-captions. Además, para cerrar los diagramas se tuvo el mismo problema que el anterior, donde se cambio el archivo propiedades de tinyuml-captions_de_DE . Además, se tuvo que modificar una función en AppFrame la cual es getCurrentEditor para que tinyUml se pudiera editar en los distintos diagramas agregado después de cerrarlos.  




