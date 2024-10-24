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

<img width="851" alt="image" src="https://github.com/user-attachments/assets/085c7b15-dc13-4e67-b7fd-33038be547e8">

2. **Página de Juego (game.php)**
   - **Descripción:** Muestra el tablero de 10x10 con los barcos colocados de manera aleatoria. El usuario puede interactuar con el tablero para hacer clic en las casillas.
   - **Elementos principales:**
     - Tablero de juego 10x10.
     - Temporizador visible.
     - Contador de puntos.
     - Notificaciones que muestran el transcurso de la partida. 

<img width="851" alt="image" src="https://github.com/user-attachments/assets/f1e32786-bf7d-4f41-b06b-4e15c069011f">

3. **Página de Juego (game.php)**
- **Descripción:** Al finalizar la partida, el usuario podrá escribir su nombre para guardarlo en el ranking y tendrá la opción de ir al "Ranking" (`ranking.php`) o volver al "Inicio" (`index.php`).

<img width="851" alt="image" src="https://github.com/user-attachments/assets/f480246f-ecd8-4571-8afc-617d21065236">

4. **Página de Ranking (ranking.php)**
   - **Descripción:** Muestra el "Hall of Fame" con los mejores resultados de los jugadores, junto con sus nombres, puntuaciones y fechas.
   - **Elementos principales:**
     - Lista de los 25 mejores resultados.
     - Paginador si hay más de 25 resultados.
   - **Navegación:**
     - Botón "Home" lleva a `index.php`.

<img width="851" alt="image" src="https://github.com/user-attachments/assets/6b1432e7-025d-4f2a-a424-56b4581e103e">
