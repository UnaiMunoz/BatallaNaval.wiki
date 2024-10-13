# Look & Feel del Proyecto Battleship

## Temática General

El diseño del juego **Battleship** sigue una temática náutica, acorde con el concepto del juego clásico de "Batalla Naval". El objetivo es crear una experiencia visual que transporte al usuario al ambiente de una batalla marítima, manteniendo un estilo moderno y atractivo para facilitar la jugabilidad en dispositivos web.

## Colores Principales

Se ha seleccionado una paleta de colores que refuerza la temática marítima, asegurando una interfaz clara y legible:

- **Azul Marino (#001f3f):** Representa el océano y será el color principal de fondo en las pantallas de juego.
- **Blanco (#ffffff):** Para el texto y detalles en los botones, aportando claridad y contraste.
- **Gris Acero (#d1d1d1):** Usado para las casillas del tablero antes de ser descubiertas, simulando la niebla de la guerra en el mar.
- **Rojo (#ff4136):** Para las notificaciones de impacto ("Tocado" o "Tocado y Hundido") y otros mensajes de error o alerta.
- **Verde (#2ecc40):** Para notificaciones de éxito, como la victoria o las acciones correctas.
- **Amarillo (#ffdc00):** Usado para destacar opciones como los botones de acción y notificaciones de advertencia.

## Tipografía

Se ha elegido una fuente moderna y de fácil lectura, con el siguiente esquema:

- **Fuente principal:** *Roboto* o *Arial* (en caso de no estar disponible). Estas fuentes sans-serif aseguran legibilidad tanto en dispositivos móviles como en escritorio.
- **Estilos tipográficos:** 
  - **Títulos:** Roboto Bold, 24px.
  - **Texto principal:** Roboto Regular, 16px.
  - **Botones:** Roboto Medium, 18px, en mayúsculas.

## Estilo de los Elementos Interactivos

- **Botones:** Los botones principales de acción tendrán bordes redondeados, con un fondo azul marino y texto en blanco. Al pasar el cursor por encima (hover), cambiarán a un tono más oscuro de azul para indicar interactividad.
- **Tablero de juego:** El tablero será una cuadrícula de 10x10 con casillas cuadradas de un tamaño que permita una visualización clara. Las casillas sin descubrir tendrán un color gris acero, mientras que las casillas descubiertas mostrarán agua (gris claro) o impacto (rojo para "tocado" y verde para "hundido").
- **Efectos visuales:** Se incluirán sutiles efectos de animación, como desvanecimientos (fade) al mostrar mensajes de éxito o error, y transiciones suaves al clicar casillas o botones.

## Imágenes y Estética General

- **Iconografía:** Las imágenes y gráficos serán simples pero efectivos, utilizando iconos de barcos, agua y explosiones para representar las acciones del juego. Estos gráficos se mantendrán en un estilo vectorial minimalista para no sobrecargar visualmente al usuario.
- **Landing Page:** La pantalla principal tendrá una imagen de fondo difusa de una batalla naval, con un título grande y atractivo en la parte superior que invite a jugar. Se presentarán dos opciones principales: "Jugar partida clásica" y "Hall of Fame".
- **Animaciones y Efectos:** Se añadirán pequeñas animaciones, como el movimiento de las olas en el fondo o un ligero "parpadeo" en los botones de acción al pasar el cursor.

## Adaptabilidad y Responsividad

El diseño está optimizado para diferentes tamaños de pantalla, asegurando que tanto en dispositivos móviles como en escritorio la experiencia de usuario sea coherente y cómoda. Los elementos se ajustarán automáticamente para mantener la claridad y usabilidad en pantallas pequeñas, y el tablero de juego será interactivo con gestos táctiles.

## Estilo del CSS

Todo el diseño y estilo visual se gestiona a través de un único archivo `style.css`, ubicado en la raíz del proyecto. Este archivo contiene la definición de todos los colores, fuentes, tamaños y estilos mencionados anteriormente, centralizando el manejo del look & feel del juego.
