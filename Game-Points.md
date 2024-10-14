# Algoritmo para calcular los puntos

* Cada vez que el jugador toca un barco enemigo suma 50 puntos a su marcador.

* Si el jugador haces más de 5 turnos seguidos sin tocar ningún barco, es decir, 5 turnos seguidos de agua le restan 50 puntos.

* Cada 30 segundos de juego se restan un 25% de los puntos actuales del jugador.

* Si el jugador hunde un barco completo sin fallar un solo turno, los puntos acumulados se multiplicarán por la longitud del barco hundido.

* Si en el primer turno el jugador elimina el barco de 2 casillas, se eliminará el descuento del 25% que hay cada 30 segundos. 

## Escenario de Partida

Turno 1:

    Acción: El jugador elimina un barco de 2 casillas.
    Puntos acumulados: 50 (puntos por tocar)×2 (longitud del barco)=10050 (puntos por tocar)×2 (longitud del barco)=100 puntos.
    Descuento por tiempo: No se aplica, ya que se elimina el descuento del 25% durante los primeros 30 segundos.

Turno 2:

    Acción: El jugador toca un barco enemigo.
    Puntos acumulados: 100+50=150100+50=150 puntos.

Turno 3:

    Acción: El jugador toca otro barco enemigo.
    Puntos acumulados: 150+50=200150+50=200 puntos.

Turno 4:

    Acción: El jugador toca otro barco enemigo.
    Puntos acumulados: 200+50=250200+50=250 puntos.

Turno 5:

    Acción: El jugador toca otro barco enemigo.
    Puntos acumulados: 250+50=300250+50=300 puntos.

Turno 6:

    Acción: El jugador hace un turno de agua.
    Puntos acumulados: 300300 puntos (sin cambios, ya que no se resta nada).

Turno 7:

    Acción: El jugador hace un segundo turno de agua.
    Puntos acumulados: 300300 puntos (sin cambios, aún no se ha superado 5 turnos de agua).

Turno 8:

    Acción: El jugador hace un tercer turno de agua.
    Puntos acumulados: 300300 puntos (sin cambios).

Turno 9:

    Acción: El jugador hace un cuarto turno de agua.
    Puntos acumulados: 300300 puntos (sin cambios).

Turno 10:

    Acción: El jugador hace un quinto turno de agua.
    Puntos acumulados: 300−50=250300−50=250 puntos (se aplica el descuento por haber superado los 5 turnos de agua). 


