# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Proyecto

Clon de Asteroids (UI y README en español) en HTML5 Canvas puro. Sin dependencias, sin bundler, sin package.json, sin tests, sin linter. La demo se publica con GitHub Pages.

## Ejecutar

Abrir `index.html` en el navegador, o servir estático: `npx serve .` (http://localhost:3000).

## Arquitectura

Todo el juego vive en `game.js` (cargado por `index.html`, canvas fijo de 800x600, constantes `W`/`H`). Orden del archivo, de arriba abajo:

- **Input**: mapas `keys` (tecla mantenida) y `justPressed` (flanco de un frame); se leen con `pressed(code)`.
- **Utils**: `wrap` (bordes toroidales: toda entidad envuelve), `dist`, `rand`, `randInt`.
- **Entidades** (clases): `Bullet`, `Asteroid`, `Ship`, `Particle`. Cada una tiene su propio update/draw.
- **Tablas de tamaño de asteroide**: `RADII`, `SPEEDS`, `POINTS` indexadas por tamaño 1/2/3 (índice 0 sin uso). Tamaño 3 se parte en 2, 2 en 1. Ojo: tamaño 1 (pequeño) = 100 pts, tamaño 3 (grande) = 20 pts.
- **Estado del juego**: globales `let` a nivel de módulo (`ship, bullets, asteroids, particles, score, lives, level, state, deadTimer`). `state` es `'playing' | 'dead' | 'gameover'`. `initGame`, `nextLevel`, `spawnAsteroids`, `explode`, `killShip` las modifican.
- **`update(dt)` / `draw()`**: colisiones, puntaje y transiciones de estado en `update`; HUD y overlays en `draw`.
- **Loop**: `requestAnimationFrame(loop)` con delta time (`lastTime`); `initGame()` se llama una vez al final.

Los power-ups y el asteroide estrella fugaz fueron eliminados (ver git log); el README aún los menciona.
