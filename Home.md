Welcome to the tp03-2022-NicoMagro wiki!
## ¿Qué es una wiki?
Una wiki es un espacio que te otorga github para compartir contenido acerca de tu proyecto(Como usarlo, como lo desarrollaste, etc). Se diferencia de un archivo README porque este ultimo es para describir brevemente lo que hace tu proyecto. Lo que te permite hacer la wiki es dar una explicación mas detallada y extensa de lo que hace. 

## DIFERENCIA ENTRE MEMORIA DINAMICA Y ESTATICA
Características de cada una:


MEMORIA ESTATICA: Es la que se maneja tradicionalmente, cuyas características son:
* Se define explícitamente al declarar una variable, ya sea global o local.
* El compilador genera automáticamente el espacio de memoria.
* Se mantiene fija durante toda la vida de la variable.

MEMORIA DINAMICA: Permite crear o destruir espacios de la memoria, según indicaciones del programador durante la ejecución del programa, sus características son:
* Utiliza una parte de la memoria principal denominada heap.
* Apoya el uso eficiente de la memoria durante la ejecución
* Requiere de apuntadores que almacenen direcciones de memoria real.
* Para reservar memoria se hace uso en lenguaje C de malloc y free.
* Cada vez que se reserve memoria para la ejecucion de un programa, esta debe ser liberada antes de salir del programa.

### Cuando Utilizar memoria dinámica o estática
El uso de memoria dinámica es necesario cuando no se sabe el numero exacto de elementos a tratar, ya que si se usa memoria estatica, estos datos no pueden cambiarse durante la ejecución y tampoco ser liberada manualmente.

