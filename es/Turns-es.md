[English](Turns) | **Español** | [Português](Turns-pt-BR) | [Русский](Turns-ru)

[A3D_GetRouteTurn](A3D_GetRouteTurn-es) y [A3D_GetRouteProgress](A3D_GetRouteProgress-es) dan los giros de una ruta como un `A3D_TURN`, según el ángulo entre la carretera antes del cruce y la carretera después.

| Giro | Valor | Ángulo |
| --- | --- | --- |
| `A3D_TURN_NONE` | `0` | No quedan giros, lo siguiente es el final |
| `A3D_TURN_SLIGHT_LEFT` | `1` | De 25 a 60 grados a la izquierda |
| `A3D_TURN_LEFT` | `2` | De 60 a 120 grados a la izquierda |
| `A3D_TURN_SHARP_LEFT` | `3` | De 120 a 160 grados a la izquierda |
| `A3D_TURN_SLIGHT_RIGHT` | `4` | De 25 a 60 grados a la derecha |
| `A3D_TURN_RIGHT` | `5` | De 60 a 120 grados a la derecha |
| `A3D_TURN_SHARP_RIGHT` | `6` | De 120 a 160 grados a la derecha |
| `A3D_TURN_BACK` | `7` | Más de 160 grados, o dar la vuelta |

## Qué giros cuentan

- Solo dan giros los cruces donde se encuentran más de dos caminos, además de dar la vuelta. Una carretera que se curva entre cruces, por cerrada que sea la curva, no da ninguno.
- Un cambio de menos de 25 grados es seguir recto, y no da giro.
- Los giros a menos de 25 metros entre sí cuentan como uno, con sus ángulos sumados. Cruzar una avenida dividida para girar a la izquierda es un giro a la izquierda, no un giro a la izquierda y otro a la derecha.
- Una ruta que empieza en contra del `heading` de [A3D_FindRoute](A3D_FindRoute-es) comienza con `A3D_TURN_BACK` en su primer punto.

## Lo que cuestan

Las rutas para vehículos pagan cada giro mientras buscan: dos segundos a la derecha, cinco a la izquierda y treinta para dar la vuelta. Un giro a la derecha es más barato porque no cruza ningún carril del tráfico que viene en sentido contrario. Seguir recto no cuesta nada, y un giro de menos de 30 grados cuenta como seguir recto. Consulta [Tipos de ruta](Route-Types-es).
