# Wireframe y Navegación del Proyecto Battleship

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

2. **Página de Juego (game.php)**
   - **Descripción:** Muestra el tablero de 10x10 con los barcos colocados de manera aleatoria. El usuario puede interactuar con el tablero para hacer clic en las casillas.
   - **Elementos principales:**
     - Tablero de juego 10x10.
     - Temporizador visible.
     - Contador de puntos.
     - Botón para reiniciar la partida.
   - **Navegación:**
     - Al finalizar la partida (victoria o derrota), la página redirige a `win.php` o `lose.php`.
     - En caso de victoria, el usuario tiene la opción de ir al "Ranking" (`ranking.php`) o volver al "Inicio" (`index.php`).

3. **Página de Victoria (win.php)**
   - **Descripción:** Muestra un mensaje de victoria al usuario junto con su puntuación final.
   - **Elementos principales:**
     - Mensaje de "¡Victoria!".
     - Puntuación obtenida.
     - Botones "Ranking" y "Inicio".
   - **Navegación:**
     - Botón "Ranking" lleva a `ranking.php`.
     - Botón "Inicio" lleva a `index.php`.

4. **Página de Derrota (lose.php)**
   - **Descripción:** Muestra un mensaje de derrota al usuario.
   - **Elementos principales:**
     - Mensaje de "Has perdido".
     - Botones "Ranking" y "Inicio".
   - **Navegación:**
     - Botón "Ranking" lleva a `ranking.php`.
     - Botón "Inicio" lleva a `index.php`.

5. **Página de Ranking (ranking.php)**
   - **Descripción:** Muestra el "Hall of Fame" con los mejores resultados de los jugadores, junto con sus nombres, puntuaciones y fechas.
   - **Elementos principales:**
     - Lista de los 25 mejores resultados.
     - Paginador si hay más de 25 resultados.
   - **Navegación:**
     - Botón "Inicio" lleva a `index.php`.

## Navegación General entre Páginas

- El flujo principal del juego es desde `index.php` a `game.php`, y dependiendo del resultado de la partida, se navega a `win.php` o `lose.php`.
- En cualquier momento, el usuario puede volver al inicio o consultar el "Ranking" desde las páginas de victoria, derrota o la página principal.
- La página `ranking.php` muestra los mejores resultados y permite la navegación de vuelta a la página de inicio (`index.php`).

## Diagrama del Wireframe

A continuación, se muestra un esquema visual simplificado de la navegación entre las páginas:

