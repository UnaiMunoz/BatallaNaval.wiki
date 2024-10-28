# Implementació IA

## 1. Tret inicial aleatori

     - La IA comença la partida realitzant trets aleatoris sobre el tauler. Els primers tirs es fan sense cap patró fins que s’aconsegueix impactar una xarxa.

## 2. Detecció d'impacte

     - Quan la IA detecta que ha tocat una xarxa, activa el mode de cerca i explora les caselles adjacents (a dalt, a baix, a l'esquerra i a la dreta) per determinar la direcció correcta del servidor. Aquesta cerca estarà activa fins a destruir completament el servidor.

## 3. Retorn als trets aleatoris

     - Un cop la IA aconsegueix destruir un servidor, torna a fer dispars aleatoris al tauler fins a trobar una altra xarxa.