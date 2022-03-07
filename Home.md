Sustentación

## para el punto 1

En el primer punto me puse a pensar como podría llenar  los arreglo , lo primero que hice fue leer la consola con fgets  donde saque el primer valor de lo leído en la consola ,este valor lo coloque en una variable tipo chat [] y luego elimine  el espacio vacío que quedo en el chat[] para poder asignar el valor directamente parr->size , luego le asigne el espacio de memoria al puntero parr->pdata usando  malloc con el dato de cuantas posiciones tiene el arreglo , ahora como necesitaba asignar los valores al puntero , utilice  un for para los otros datos de la consola, se asignen al puntero .

## para el punto 2

Como ya tenia los arreglos para comparar  hice lo siguiente , pada poder comprobar si se repite los valores entre los arreglos  hice dos for donde se comprueba si hay repetidos dentro del segundo  for  y dentro de el segundo for cree otro for donde utilice  un arreglo de char para almacenar los valores repetidos  y una variable para tener control de este , ya que dentro de mi logica si se comprueba una vez un repetido se asigna el valor al arreglo de char y se suma el contador de repetidos y asi se cambia el espacio dentro del arreglo para almacenar el futuro dato ,  si vuelve a pasar el mismo repetido ,el tercer for  lo comprueba si ya esta  , y  si esta, el contador de repetidos hará que no se asigne al arreglo de char y se repite  los for hasta que se termine de comprobar . luego cree con el contador que hacia para almacenar el char [] lo use para asignar el espacio a  arrOut->size y luego con esto , el malloc le asigno el espacio de la memoria  como hice con el primer ejercicio y luego al  arrOut->pdata lo llene en un for utilizando el  arreglo de char donde era que se almacenaban los números repetidos  
