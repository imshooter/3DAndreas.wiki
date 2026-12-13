[English](A3D_GetRoutePoint) | **Español** | [Português](A3D_GetRoutePoint-pt-BR) | [Русский](A3D_GetRoutePoint-ru)

Lee un punto de una ruta.

```pawn
native bool:A3D_GetRoutePoint(Route:routeid, index, &Float:x, &Float:y, &Float:z);
```

## Parámetros

| Parámetro | Descripción |
| --- | --- |
| `Route:routeid` | Ruta que se lee. |
| `index` | Índice del punto, desde `0`. |
| `&Float:x` | Punto en el eje X. |
| `&Float:y` | Punto en el eje Y. |
| `&Float:z` | Punto en el eje Z. |

## Devuelve

- `true` si se leyó el punto.
- `false` si la ruta o el punto no existen.

## Observaciones

El primer punto es donde el inicio se une a los caminos, y el último, donde se une el final. En una caminata sobre la [malla de navegación](Navigation-Mesh-es), son el propio inicio y el propio final, puestos sobre el suelo. La altura es la de los caminos del juego, cerca del suelo.

## Ejemplo

Coloca un checkpoint de carrera en un punto de una ruta, apuntando al siguiente.

```pawn
stock bool:ShowCheckpoint(playerid, Route:routeid, index) {
    new
        Float:x,
        Float:y,
        Float:z,
        Float:nextX,
        Float:nextY,
        Float:nextZ
    ;

    if (!A3D_GetRoutePoint(routeid, index, x, y, z)) {
        return false;
    }

    if (!A3D_GetRoutePoint(routeid, index + 1, nextX, nextY, nextZ)) {
        SetPlayerRaceCheckpoint(playerid, CP_TYPE_GROUND_FINISH, x, y, z, x, y, z, 8.0);

        return true;
    }

    SetPlayerRaceCheckpoint(playerid, CP_TYPE_GROUND_NORMAL, x, y, z, nextX, nextY, nextZ, 8.0);

    return true;
}
```

## Relacionado

- [A3D_GetRoutePointCount](A3D_GetRoutePointCount-es): Cantidad de puntos de una ruta, desde su inicio hasta su final.
- [A3D_GetRoutePoints](A3D_GetRoutePoints-es): Copia puntos de una ruta en tres arrays.
- [A3D_GetRouteProgress](A3D_GetRouteProgress-es): Encuentra dónde está un punto a lo largo de una ruta: la distancia que falta, la distancia a la ruta y el próximo giro.
