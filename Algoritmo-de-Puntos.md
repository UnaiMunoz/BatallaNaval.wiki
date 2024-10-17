# Algoritmo para calcular los puntos

* Cada vez que el jugador toca un barco enemigo suma 50 puntos a su marcador.

* Si el jugador haces más de 5 turnos seguidos sin tocar ningún barco, es decir, 5 turnos seguidos de agua le restan 50 puntos.

* Si el jugador hunde un barco completo sin fallar un solo turno, los puntos acumulados se multiplicarán por la longitud del barco hundido.

* Si en el los 2 primeros turnos el jugador elimina el barco de 2 casillas, se le sumaran 3000 puntos a su marcador.

* El jugador recibirá una bonificación de puntos que dependerá del tiempo que tarde en completar el juego.

## Escenario de Partida
 
**Turno 1:**

* Acción: El jugador toca un barco enemigo.
* Puntos acumulados: 50 puntos.

**Turno 2:**

* Acción: El jugador toca y hunde el barco de 2 casillas enemigo.
* Puntos acumuladors: 50 + 50 + 3000 = 3100 puntos.

**Turno 3:**

* Acción: El jugador hace un primer turno de agua.
* Puntos acumulados: 3100 puntos.

**Turno 4:**

* Acción: El jugador hace un segundo turno de agua.
* Puntos acumulados: 3100 puntos.

**Turno 5:**

* Acción: El jugador hace un tercer turno de agua.
* Puntos acumulados: 3100 puntos.

**Turno 6:**

* Acción: El jugador hace un cuarto turno de agua.
* Puntos acumulados: 3100 puntos. 

**Turno 7:**

* Acción: El jugador toca un quinto enemigo.
* Puntos acumulados: 3100 - 50 = 3050 puntos.

**Turno Final:**

* Acción: El jugador toca y hunde el último barco.
* Puntos acumulados: 3450 + 50 = 3500 puntos.
* Bonus de tiempo: (3500 + Bonus Tiempo) = Puntos finales.