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
     - Botón "Jugar Partida Clásica" lleva a `game.php`.
     - Botón "Hall of Fame" lleva a `ranking.php`.

<img width="834" alt="image" src="https://github.com/user-attachments/assets/285715d3-d339-4561-901f-2113d23866a4">

2. **Página de Juego (game.php)**
   - **Descripción:** Muestra el tablero de 10x10 con los barcos colocados de manera aleatoria. El usuario puede interactuar con el tablero para hacer clic en las casillas.
   - **Elementos principales:**
     - Tablero de juego 10x10.
     - Temporizador visible.
     - Contador de puntos.
     - Sección de mensajes para mostrar el transcurso de la partida.
   - **Navegación:**
     - Al finalizar la partida (victoria o derrota), la página redirige a `win.php` o `lose.php`.
     - En caso de victoria, el usuario podrá escribir su nombre para guardarlo en el ranking y tendrá la opción de ir al "Ranking" (`ranking.php`) o volver al "Inicio" (`index.php`).

<img width="834" alt="image" src="https://github.com/user-attachments/assets/e2fd237e-fb19-40bf-ae5a-5419b5e94ff7">

3. **Página de Victoria (win.php)**


4. **Página de Derrota (lose.php)**


5. **Página de Ranking (ranking.php)**
   - **Descripción:** Muestra el "Hall of Fame" con los mejores resultados de los jugadores, junto con sus nombres, puntuaciones y fechas.
   - **Elementos principales:**
     - Lista de los 25 mejores resultados.
     - Paginador si hay más de 25 resultados.
   - **Navegación:**
     - Botón "Home" lleva a `index.php`.

<img width="781" alt="image" src="https://github.com/user-attachments/assets/44f96ceb-4332-42d1-9fed-756a67cfe109">
