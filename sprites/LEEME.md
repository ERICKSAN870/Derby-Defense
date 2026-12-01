# Sprites de Derby Defense — guía para dibujarlos

En esta carpeta hay dos imágenes de referencia con los sprites actuales del juego:

- **`referencia_grande.png`**: todos los personajes aumentados x4, con sus nombres, para verlos bien.
- **`plantilla_tamano_real.png`**: los mismos sprites a su **tamaño real**, para dibujar encima.

## Medidas

- Cada sprite mide **28 × 34 píxeles** (contando el borde negro).
- Fondo **transparente** (PNG).
- Los **pies tocan el borde de abajo** del cuadro, y el personaje mira hacia la derecha.
- Pixel art sin suavizado (sin antialiasing). El borde exterior es negro (`#111111`).

## Qué dibujar por personaje

Una tira de **6 cuadros en fila** (168 × 34 px en total), en este orden:

| Cuadro | Qué es |
|---|---|
| 1 | Nivel 0: ropa de entrenamiento |
| 2 | Nivel 1: con su accesorio |
| 3 | Nivel 2: uniforme escolar |
| 4 | Nivel 3: traje de carrera |
| 5 | Nivel 4: traje de carrera con corona |
| 6 | Pose de **ataque** (brazo levantado) |

Si solo da tiempo a hacer uno, basta con el **cuadro 4** (traje de carrera) y se usa para todos.

## Nombres de los archivos

Cada tira se guarda con el nombre del personaje:

| Archivo | Personaje |
|---|---|
| `kaze.png` | Kaze Hayate |
| `luna.png` | Luna Silverline |
| `hana.png` | Hana Momiji |
| `stella.png` | Stella Aria |
| `yuki.png` | Yuki Shirayuki |
| `mame.png` | Mame Hatake |
| `rin.png` | Rin Takane |
| `kiri.png` | Kiri Kazama |
| `aoi.png` | Aoi Raiko (heroína) |
| `mochi.png` | Mochi Mochizuki (heroína) |
| `tetsu.png` | Tetsu Hagane (heroína) |
| `kuro.png` | Kuro Yozora (heroína) |
| `sora.png` | Sora Hibari (heroína) |
| `hime.png` | Hime Sakura (heroína) |

Cuando estén listos, se pasan los PNG y se integran en el juego.
