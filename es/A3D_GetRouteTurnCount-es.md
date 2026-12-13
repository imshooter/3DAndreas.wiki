[English](A3D_GetRouteTurnCount) | **Español** | [Português](A3D_GetRouteTurnCount-pt-BR) | [Русский](A3D_GetRouteTurnCount-ru)

Cantidad de giros de una ruta.

```pawn
native A3D_GetRouteTurnCount(Route:routeid);
```

## Parámetros

| Parámetro | Descripción |
| --- | --- |
| `Route:routeid` | Ruta que se lee. |

## Devuelve

- La cantidad de giros.
- `0` si la ruta no existe.

## Observaciones

Solo cuentan los giros en los cruces, donde un conductor elige un camino. Una carretera que se curva entre cruces no da ningún giro. Una ruta de unos pocos kilómetros tiene unos diez.

## Ejemplo

```pawn
stock PrintTurns(Route:routeid) {
    new
        Float:x,
        Float:y,
        Float:z,
        Float:distance,
        A3D_TURN:turn
    ;

    for (new index, count = A3D_GetRouteTurnCount(routeid); index != count; ++index) {
        turn = A3D_GetRouteTurn(routeid, index, x, y, z, distance);
        printf("after %.0f metres, turn %i", distance, _:turn);
    }
}
```

## Relacionado

- [A3D_GetRouteTurn](A3D_GetRouteTurn-es): Lee un giro de una ruta, en un cruce donde se encuentran más de dos caminos.
- [A3D_GetRouteProgress](A3D_GetRouteProgress-es): Encuentra dónde está un punto a lo largo de una ruta: la distancia que falta, la distancia a la ruta y el próximo giro.
