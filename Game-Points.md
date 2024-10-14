# Algoritmo para calcular los puntos

* Cada vez que el jugador toca un barco enemigo suma 50 puntos a su marcador.

* Si el jugador haces más de 5 turnos seguidos sin tocar ningún barco, es decir, 5 turnos seguidos de agua le restan 50 puntos.

* Cada 30 segundos de juego se restan un 25% de los puntos actuales del jugador.

* Si el jugador hunde un barco completo sin fallar un solo turno, los puntos acumulados se multiplicarán por la longitud del barco hundido.

* Si en el primer turno el jugador elimina el barco de 2 casillas, se eliminará el descuento del 25% que hay cada 30 segundos. 

## Escenario de Partida
 
Turno 1:

* > Acción: El jugador elimina un barco de 2 casillas.
* > Puntos acumulados: 50 (puntos por tocar)×2 (longitud del barco)=10050 (puntos por tocar)×2 (longitud del barco)=100 puntos.
* > Descuento por tiempo: No se aplica, ya que se elimina el descuento del 25% durante los primeros 30 segundos.