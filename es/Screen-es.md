[English](Screen) | **Español** | [Português](Screen-pt-BR) | [Русский](Screen-ru)

Las natives de pantalla calculan lo que ve un jugador a partir de la cámara que envía su cliente, y dan posiciones en las unidades de los text draws.

| Native | Pregunta |
| --- | --- |
| [A3D_WorldToScreen](A3D_WorldToScreen-es) | ¿Dónde aparece un punto del mundo? |
| [A3D_ScreenToWorld](A3D_ScreenToWorld-es) | ¿Hacia dónde mira un punto de la pantalla? |
| [A3D_GetScreenTarget](A3D_GetScreenTarget-es) | ¿Qué muestra un punto de la pantalla? |
| [A3D_IsPointOnScreen](A3D_IsPointOnScreen-es) | ¿Aparece un punto, y está tapado? |
| [A3D_GetPlayersOnScreen](A3D_GetPlayersOnScreen-es), [A3D_GetVehiclesOnScreen](A3D_GetVehiclesOnScreen-es), [A3D_GetActorsOnScreen](A3D_GetActorsOnScreen-es) | ¿Quién aparece? |

## Coordenadas

La pantalla mide 640 unidades de ancho y 448 de alto, desde la esquina superior izquierda. Son las unidades que usan todos los text draws, sea cual sea la resolución del jugador. Su centro es `320.0`, `224.0`, el punto al que mira la cámara.

Un punto al lado de la pantalla recibe coordenadas fuera de ella, por debajo de `0.0` o por encima de `640.0` y `448.0`. Un punto detrás de la cámara no recibe ninguna.

## La cámara

El cliente envía su cámara con los datos de puntería, mientras el jugador está a pie:

- su posición y la dirección a la que mira;
- su zoom, que open.mp convierte en el campo de visión horizontal: `70` grados normalmente, y hasta `35` cuando un arma o la cámara hacen zoom;
- la relación de aspecto de la pantalla, como `1.33` para 4:3 y `1.78` para 16:9.

La altura de la vista sale de su anchura y de la relación de aspecto. Sin zoom ni relación de aspecto, se usan `70` grados y 4:3. Para un jugador que todavía no envió una cámara, todas las natives devuelven `false` o no encuentran a nadie.

## Límites

- Los datos son los últimos que envió el cliente, así que una cámara que gira rápido va un poco atrasada.
- El cliente envía su cámara mientras el jugador está a pie, así que en un vehículo la última cámara enviada puede ser antigua.
- Los bots del componente de NPC rellenan el zoom y la relación de aspecto con valores propios, así que solo un cliente real muestra si una marca queda bien en la pantalla.
- Los mods que cambian el campo de visión o estiran la pantalla separan lo que ve el jugador de lo que calcula el componente.

## Ejemplo

Una marca que se queda sobre un vehículo está en la página de [A3D_WorldToScreen](A3D_WorldToScreen-es). Un ataque aéreo sobre una cuadrícula de celdas en las que se puede hacer clic está en la página de [A3D_GetScreenTarget](A3D_GetScreenTarget-es).
