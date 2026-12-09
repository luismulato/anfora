# Algoritmo de persecución de los fantasmas en Pac-Man (1980)

**Fuente:** https://youtube.com/shorts/mZ9WPpCVYG8?si=-3oD_YbGyB8y5VTJ
**Fecha archivado:** 2026-12-08
**Tipo:** Video de YouTube
**Canal:** [Desarmado](https://www.youtube.com/@DesarmadoYoutube) — 312 mil suscriptores (Descubre cómo funcionan las cosas y los secretos que esconden los objetos cotidianos)

## Resumen

Explicación técnica del sistema de inteligencia artificial diseñado por Toru Iwatani para los fantasmas de Pac-Man (Namco, 1980). Cada entidad opera mediante una regla geométrica simple basada en casillas objetivo, distancia en línea recta y ciclos de ataque en oleadas.

## Recursos clave mencionados

- Video original: [Los fantasmas del Pac-Man NO te persiguen… bueno, solo uno](https://youtube.com/shorts/mZ9WPpCVYG8?si=-3oD_YbGyB8y5VTJ)
- *The Pac-Man Dossier* — Jamey Pittman
- *Programmers at Work* — Susan Lammers (1986)

## Hallazgos

- **Regla de navegación única:** en cada intersección del tablero, cada fantasma evalúa qué camino lo acerca más en línea recta a su casilla objetivo, sin contemplar callejones sin salida ni poder dar media vuelta (salvo al cambiar de modo).
- **Especialización por casilla objetivo:**
  - **Rojo (*Oikake*):** apunta directamente a la casilla actual del jugador.
  - **Rosa (*Machibuse*):** apunta 4 casillas delante de la dirección del jugador para emboscarlo.
  - **Celeste (*Kimagure*):** toma la casilla ubicada 2 espacios delante del jugador, traza un vector desde el fantasma rojo hasta ese punto y lo duplica, generando un efecto de pinza.
  - **Naranja (*Otoboke*):** persigue al jugador como el rojo cuando está lejos, pero al acercarse a menos de 8 casillas cambia su objetivo a su esquina inferior izquierda.
- **Ataque en oleadas:** el diseño alterna fases de dispersión y persecución (aproximadamente 20 segundos en el primer nivel) para evitar que los cuatro fantasmas actúen en fila. El cambio de modo se distingue porque los cuatro dan media vuelta simultáneamente.
- **Bug de desbordamiento (*overflow*):** en el código original, cuando el jugador mira hacia arriba, un desbordamiento aritmético hace que el fantasma rosa apunte 4 casillas arriba y 4 a la izquierda, error que también hereda el fantasma celeste al depender del mismo cálculo de referencia.
