# Algoritmo para calcular los puntos

* Cada vez que el jugador toca un barco enemigo suma 50 puntos a su marcador.

* Si el jugador haces más de 5 turnos seguidos sin tocar ningún barco, es decir, 5 turnos seguidos de agua le restan 50 puntos.

* Si el jugador hunde un barco completo sin fallar un solo turno, los puntos acumulados se multiplicarán por la longitud del barco hundido.

* Si en el los 2 primeros turnos el jugador elimina el barco de 2 casillas, se le sumaran 3000 puntos a su marcador.

* El jugador recibirá una bonificación de puntos que dependerá del tiempo que tarde en completar el juego.

## Escenario de Partida
 
Turno 1:

* Acción: El jugador toca un barco enemigo.
* Puntos acumulados: 50 puntos.

Turno 2:

* Acción: El jugador toca y hunde el barco de 2 casillas enemigo.
* Puntos acumuladors: (50 + 50) x 2 = 200 puntos.
* Descuento por tiempo: No se aplicarà durante toda la partida ya que ha eliminado el barco de 2 casillas.

Turno 3:

* Acción: El jugador hace un primer turno de agua.
* Puntos acumulados: 200 puntos.

Turno 4:

* Acción: El jugador hace un segundo turno de agua.
* Puntos acumulados: 200 puntos.

Turno 5:

* Acción: El jugador hace un tercer turno de agua.
* Puntos acumulados: 200 puntos.

Turno 6:

* Acción: El jugador hace un cuarto turno de agua.
* Puntos acumulados: 200 puntos. 

Turno 7:

* Acción: El jugador toca un quinto enemigo.
* Puntos acumulados: 200 - 50 = 150 puntos.