#      Proyecto Integrador -- PONG

**Fecha:** 9 de diciembre de 2026

**Nombre:** Lenin Barrera



## Objetivo del sistema
Desarrollar una versión funcional del clásico juego **Atari Pong** en Python, aplicando los fundamentos de lógica de programación 
como estructuras secuenciales, condicionales y bucles, diseño algorítmico, mediante diagramas de flujo y control e integrar todo en GitHub.

---

##   Descripción de funcionalidades

El sistema simula un partido de ping pong en tiempo real entre un jugador humano y una inteligencia artificial básica.

- **Interfaz gráfica de juego:** Ventana de `800 x 600` píxeles creada con la librería estándar `turtle`, que renderiza las dos paletas laterales, la pelota central y el marcador superior.
- **Control del Jugador 1:** Desplazamiento vertical de la paleta izquierda mediante las teclas **`W`** (subir) y **`S`** (bajar), restringido dentro de los límites superior e inferior de la pantalla.
- **Inteligencia Artificial rival:** Movimiento automático de la paleta derecha que sigue la coordenada vertical de la pelota cuando supera un margen de distancia establecido.
- 
- **Físicas y rebotes:**
  - Desplazamiento continuo de la pelota mediante incrementos en sus coordenadas.
  - Rebote automático al colisionar con los bordes superior e inferior de la ventana.
  - Detección de colisiones entre la pelota y ambas paletas, invirtiendo la dirección horizontal.
- **Sistema de puntuación y reinicio:** Detección de salida de la pelota por los bordes laterales, actualización inmediata del marcador en pantalla y reinicio de la pelota al centro del campo.

---

## Requisitos y ejecución
1. Tener instalado **Python 3**.
2. Descargar el repositorio.
3. Ejecutar en la terminal.
