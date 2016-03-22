Pues breve mente tratare de explicar lo mas que pueda como crear scripts, no me voy a adentrar mucho a los detalles de programación en si, voy a asumir que saben un poco de programación, pero cuando pueda si haré referencias o comentarios al respecto. Empezamos....

### Algunas Aclaraciones
Primero que nada quiero explicar un poco sobre el porque el scripteo. El programa que maneja el server esta escrito en C++ un lenguaje de programacion muy estable y rapido, perfecto para este tipo de cosas, el problema de este lenguaje es que es relativamente complejo de entender y ademas, que el codigo lo tienes que compilar antes de poder ser ejecutado, lo cual le agrega un grado extra de dificultad y mas que nada le quita felixbilidad a la hora de hacer cambios o intentar agregar cosas nuevas, porque habria que compilar el codigo nuevo, cerrar el server y volverlo a abrir. Es por esto que se creo un sistema en el que el codigo de C++ tiene funciones muy flexibles y hace uso de ciertas caracterizticas que el lenguaje LUA tiene disponibles, por lo tanto, mi punto principal es que: a final de cuentas, es codigo en C++ el que se ejecuta, los scripts de LUA y los archivos XML que voy a explicar fueron creados para hacer mas facil agregar y modificar funciones en el server de codigo c++.

Otra cosa que quier aclarar es que principalmente modificaremos 2 tipos de archivo:
* Archivos XML
Este es un formato normalmente utilizado para mostrar informacion de manera ordenada para configuraciones, esto es un ejemplo de un archivo XML:
```xml
<libros>
 <libro nombre="Pipi"/>
 <libro nombre="Popo" editorial="Calabaza"/>
 <libro nombre="wacara">
  <paginas>500</paginas>
 </libro>
</libros>
```

* Scripts en LUA
```lua
function matar(player_name)
 if player_name == 'Lyon Harvest' then
    player = getPlayerByName(player_name)
    player.hp = 0
 end
end

arreglo = {1,2,3,4}
print arreglo[3]


```


Este es el script creado en el lenguaje de programacion llamado LUA, pueden buscar info en google sobre esto, pero basicamente es un lenguaje que no necesitas compilar, lo que tenga tu archivo se va ejecutando secuencialmente es sumamente flexible y una de sus caracterizticas mas fuertes y chingonas son las Tablas, tiene un manejo de tablas y arrays muy mamado y facil de entender, un ejemplo de lua es:

### Elementos Scripteables
El server que usamos para levantar armada, tiene ciertas limitaciones y reglas ya definidas, lo primero que quiero cubrir es las secciones o elementos principales en los que se pueden hacer scripts y son:
* Move events
* Global events
* Talk Actions
* Creature Scripts
* Actions
* Spells
* Weapons
* NPCs
* Monsters

### Componentes
Cada uno de los elemntos que describo arriba, tiene diferentes componentes, en practicamente todos los casos son 2:
* Una definicion del elemento en el archivo XML correspondiente
* Un script LUA que tiene el codigo de lo que el elemento va a hacer.

Y en algunos casos, tambien se tiene:
* Libreria
Esto de la libreria no es mas que un chingo de funciones ya echas, que pueden ser usadas por tus scripts. 



Despues de todo ese choro, pasamos a ver cada uno de los componentes
