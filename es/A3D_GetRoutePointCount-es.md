[English](A3D_GetRoutePointCount) | **Español** | [Português](A3D_GetRoutePointCount-pt-BR) | [Русский](A3D_GetRoutePointCount-ru)

Cantidad de puntos de una ruta, desde su inicio hasta su final.

```pawn
native A3D_GetRoutePointCount(Route:routeid);
```

## Parámetros

| Parámetro | Descripción |
| --- | --- |
| `Route:routeid` | Ruta que se lee. |

## Devuelve

- La cantidad de puntos.
- `0` si la ruta no existe.

## Observaciones

Una ruta tiene un punto en cada nodo de los caminos que sigue, y uno donde empieza y otro donde termina. En las carreteras, los nodos están a unos quince metros entre sí, más juntos en las curvas, así que una ruta de punta a punta del mapa tiene algunos cientos de puntos.

## Ejemplo

```pawn
stock PrintRoute(Route:routeid) {
    new
        Float:x,
        Float:y,
        Float:z
    ;

    for (new index, count = A3D_GetRoutePointCount(routeid); index != count; ++index) {
        A3D_GetRoutePoint(routeid, index, x, y, z);
        printf("%i: %.1f %.1f %.1f", index, x, y, z);
    }
}
```

## Relacionado

- [A3D_GetRoutePoint](A3D_GetRoutePoint-es): Lee un punto de una ruta.
- [A3D_GetRoutePoints](A3D_GetRoutePoints-es): Copia puntos de una ruta en tres arrays.
