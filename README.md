# Triqui móvil

![C++](https://img.shields.io/badge/C%2B%2B-11%2B-00599C?style=for-the-badge&logo=cplusplus&logoColor=white)
![IA](https://img.shields.io/badge/IA-Espacio%20de%20estados-244C5A?style=for-the-badge)
![Algoritmo](https://img.shields.io/badge/Algoritmo-Minimax%20%2B%20Heur%C3%ADstica-4285F4?style=for-the-badge)
![Status](https://img.shields.io/badge/Estado-Finalizado-brightgreen?style=for-the-badge)

Triqui para la terminal en el que, además de poner fichas, puedes mover las que ya están en el tablero. Se juega contra una IA que elige sus jugadas con Minimax.

## Funcionalidades

- **Usuario contra IA:** al iniciar decides quién comienza. Quien empieza siempre juega con `X`.
- **Dos tipos de jugada:** poner una ficha nueva o mover una propia a una casilla adyacente.
- **Validación de jugadas:** se rechazan las casillas ocupadas o fuera del tablero, los movimientos no adyacentes y los intentos de mover fichas del rival.
- **Información de la partida:** después de cada jugada se muestran el tablero, el número de jugada, el turno y las fichas de cada jugador.
- **Tablero adaptable:** usa bordes Unicode si la configuración regional es UTF-8 y caracteres ASCII en caso contrario. `X` aparece en rojo y `O` en azul.

## Reglas

1. En cada turno, el jugador pone una ficha en una casilla vacía **o** mueve una de las suyas.
2. Solo se puede mover una casilla en horizontal o vertical, nunca en diagonal.
3. El usuario puede tener hasta 5 fichas si juega con `X` y hasta 4 si juega con `O`. Al llegar al límite, solo puede moverlas.
4. Gana quien complete tres en raya en una fila, columna o diagonal.
5. Si el tablero se llena sin ganador, hay empate.

## Compilar y ejecutar

Necesitas un compilador compatible con C++11 o posterior. No hay dependencias externas.

```bash
git clone https://github.com/lorenzoramirez-lrc/triqui-movil.git
cd triqui-movil
g++ -std=c++11 -O2 main.cpp -o triqui
./triqui
```

## Cómo jugar

Primero, elige quién comienza: `0` para la IA o `1` para el usuario. Las casillas se identifican con números del 1 al 9:

```text
┌───┬───┬───┐
│ 1 │ 2 │ 3 │
├───┼───┼───┤
│ 4 │ 5 │ 6 │
├───┼───┼───┤
│ 7 │ 8 │ 9 │
└───┴───┴───┘
```

En tu turno, elige una opción:

| Opción | Acción | Datos que pide |
| :---: | --- | --- |
| `1` | Poner una ficha nueva | Casilla de destino |
| `2` | Mover una ficha | Casilla de origen y casilla de destino |
| `0` | Salir | Ninguno |

Por ejemplo, para mover una ficha de la casilla 1 a la 2, escribe `2`, luego `1` y por último `2`.

## Cómo decide la IA

Cada estado es una configuración del tablero, y sus sucesores son los tableros que resultan de poner o mover una ficha. En su turno, la IA:

1. Genera los tableros a los que puede llegar.
2. Explora cada uno con Minimax hasta una profundidad de 6 jugadas. Ella maximiza el valor y supone que el rival lo minimiza.
3. Elige el tablero con mejor valor. Si hay empate, se queda con el primero que encontró.

La exploración se detiene antes si alguien gana o el tablero se llena. Los estados finales y los del límite de profundidad se evalúan con esta heurística:

| Situación | IA | Rival |
| --- | :---: | :---: |
| Tres en raya | +100 | −100 |
| Ficha en el centro | +3 | −3 |
| Ficha en una esquina | +2 | −2 |

Los puntos del centro y las esquinas se suman; una victoria vale siempre ±100.

## Estructura del proyecto

| Archivo | Contenido |
| --- | --- |
| [`main.cpp`](main.cpp) | Bucle principal y entrada del usuario |
| [`board.h`](board.h) | Tablero, validación de movimientos y detección del ganador |
| [`gamestate.h`](gamestate.h) | Turnos, límites de fichas e impresión en la terminal |
| [`minmax.h`](minmax.h) | Generación de sucesores, Minimax y heurística |

## Autores

Lorenzo Ramirez Calderon, Richard Castillo, Ivan Lastra y Lucas Fuentes
