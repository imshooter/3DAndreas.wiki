[English](A3D_GetRouteTurn) | **Español** | [Português](A3D_GetRouteTurn-pt-BR) | [Русский](A3D_GetRouteTurn-ru)

Lee un giro de una ruta, en un cruce donde se encuentran más de dos caminos.

Los giros a pocos metros entre sí cuentan como uno, así que cruzar una avenida dividida es un solo giro. Una ruta que empieza en contra de `heading` comienza con `A3D_TURN_BACK` en su primer punto.

```pawn
native A3D_TURN:A3D_GetRouteTurn(
    Route:routeid,
    index,
    &Float:x,
    &Float:y,
    &Float:z,
    &Float:distance = 0.0
);
```

## Parámetros

| Parámetro | Descripción | Por defecto |
| --- | --- | --- |
| `Route:routeid` | Ruta que se lee. |  |
| `index` | Índice del giro, desde `0`. |  |
| `&Float:x` | Cruce en el eje X. |  |
| `&Float:y` | Cruce en el eje Y. |  |
| `&Float:z` | Cruce en el eje Z. |  |
| `&Float:distance` | Distancia desde el inicio de la ruta hasta el cruce, en metros. | `0.0` |

## Devuelve

- El giro.
- `A3D_TURN_NONE` si la ruta o el giro no existen.

## Observaciones

El ángulo de un giro se mide entre las direcciones de las carreteras unos metros antes y después del cruce. [Giros](Turns-es) explica qué significa cada valor. Los giros a menos de 25 metros entre sí cuentan como uno, así que cruzar una avenida dividida es un giro a la izquierda y no dos.

## Ejemplo

Escribe un giro como lo lee un conductor.

```pawn
static const gTurnText[A3D_TURN][] = {
    "Continue",
    "Keep left",
    "Turn left",
    "Turn sharp left",
    "Keep right",
    "Turn right",
    "Turn sharp right",
    "Turn back"
};

stock DescribeTurn(Route:routeid, index, text[], size = sizeof (text)) {
    new
        Float:x,
        Float:y,
        Float:z,
        Float:distance,
        A3D_TURN:turn = A3D_GetRouteTurn(routeid, index, x, y, z, distance)
    ;

    format(text, size, "%s after %.0f metres", gTurnText[turn], distance);
}
```

## Relacionado

- [A3D_GetRouteTurnCount](A3D_GetRouteTurnCount-es): Cantidad de giros de una ruta.
- [A3D_GetRouteProgress](A3D_GetRouteProgress-es): Encuentra dónde está un punto a lo largo de una ruta: la distancia que falta, la distancia a la ruta y el próximo giro.
