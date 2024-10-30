# Wireframe

## Esquema de las Páginas

A continuación, se presenta el esquema de las páginas principales del proyecto **Battleship** junto con la navegación entre ellas:

1. **Landing Page (index.php)**
   - **Descripción:** Página principal donde el usuario puede elegir entre jugar una partida clásica o ver el "Hall of Fame".
   - **Elementos principales:**
     - Título del juego.
     - Botón "Jugar Partida Clásica".
     - Botón "Hall of Fame".
     - Descripción del juego.
   - **Navegación:**
     - Botón "Tutorial" lleva a `game.php`.
     - Botón "Classic Game" lleva a `game.php`.
     - Botón "Hall of Fame" lleva a `ranking.php`.

![imatge](https://github.com/user-attachments/assets/5397e4e2-3682-42bd-8c65-62f9d3cce5bb)

2. **Página de Tutorial (game.php)**
   - **Descripción:** Muestra el tablero de 10x10 con los barcos colocados de manera aleatoria. El usuario puede interactuar con el tablero para hacer clic en las casillas.
   - **Elementos principales:**
     - Tablero de juego 10x10.
     - Temporizador visible.
     - Contador de puntos.
     - Notificaciones que muestran el transcurso de la partida.

![imatge](https://github.com/user-attachments/assets/d9f1b760-dd80-469b-9f5b-3849bd975da7) 

3. **Página de Tutorial (game.php)**
- **Descripción:** Al finalizar la partida, el usuario podrá escribir su nombre para guardarlo en el ranking y tendrá la opción de ir al "Ranking" (`ranking.php`) o volver al "Inicio" (`index.php`).

![imatge](https://github.com/user-attachments/assets/a3aeee39-c48f-473b-b737-e2a83ba93017)

4. **Página de Classic Game (game.php)**
   - **Descripción:** Muestra dos tableros de 10x10 con los barcos colocados de manera aleatoria. El tablero colocado a la izquierda de la pantalla es el del jugador, es decir, en el que ataca la IA y el de la derecha es en el que la IA tiene colocados sus barcos y es donde el jugador ataca.
   - **Elementos principales:**
     - 2 Tableros de juego 10x10.
     - Temporizador visible.
     - Contador de puntos.
     - Notificaciones que muestran el transcurso de la partida.

![imatge](https://github.com/user-attachments/assets/bc889d9b-6586-4927-bf17-4fb20f069dc7)

5. **Página Win/Lose (win.php/lose.php)**

  - **Descripción:** Muestra la pagina de "Win" o "Lose" dependiendo de tu partida, si has ganado a la IA, seras dirigido a la página de win.php en cambio si la IA consigue ganarte iras a la página de lose.php
   - **Elementos principales:**
     - Opción de cambiar el nombre para guardarlo en el ranking.
   - **Navegación:**
     - Botón "Envia" envia los datos de nombre y puntos al ranking.
     - Botón "Home" lleva a `index.php`.
     - Botón "Hall of Fame" lleva a `ranking.php`.

![imatge](https://github.com/user-attachments/assets/32db288b-abd3-46bf-a10f-3a7123f4d9ab)
![imatge](https://github.com/user-attachments/assets/d8ed8d25-43ef-4f95-8dd6-8bdfa3d41572)


7. **Página de Ranking (ranking.php)**
   - **Descripción:** Muestra el "Hall of Fame" con los mejores resultados de los jugadores, junto con sus nombres, puntuaciones y fechas.
   - **Elementos principales:**
     - Lista de los 25 mejores resultados.
     - Paginador si hay más de 25 resultados.
   - **Navegación:**
     - Botón "Home" lleva a `index.php`.

<img width="851" alt="image" src="https://github.com/user-attachments/assets/6b1432e7-025d-4f2a-a424-56b4581e103e">
