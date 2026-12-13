[English](A3D_GetRoutePoints) | **Español** | [Português](A3D_GetRoutePoints-pt-BR) | [Русский](A3D_GetRoutePoints-ru)

Copia puntos de una ruta en tres arrays.

```pawn
native A3D_GetRoutePoints(
    Route:routeid,
    Float:x[],
    Float:y[],
    Float:z[],
    start = 0,
    size = sizeof (x)
);
```

## Parámetros

| Parámetro | Descripción | Por defecto |
| --- | --- | --- |
| `Route:routeid` | Ruta que se lee. |  |
| `Float:x[]` | Puntos en el eje X. |  |
| `Float:y[]` | Puntos en el eje Y. |  |
| `Float:z[]` | Puntos en el eje Z. |  |
| `start` | Índice del primer punto que se copia. | `0` |
| `size` | Espacio en cada array. | `sizeof (x)` |

## Devuelve

- La cantidad de puntos copiados.

## Observaciones

Una llamada copia tantos puntos como quepan, lo que es más rápido que una llamada por cada punto de una ruta larga. `start` y `size` permiten copiar una ruta por partes.

## Ejemplo

Bordea una ruta con conos de tráfico.

```pawn
stock LineWithCones(Route:routeid) {
    new
        Float:x[256],
        Float:y[256],
        Float:z[256],
        count = A3D_GetRoutePoints(routeid, x, y, z)
    ;

    for (new index; index < count; index += 8) {
        CreateObject(1238, x[index], y[index], z[index], 0.0, 0.0, 0.0);
    }
}
```

## Relacionado

- [A3D_GetRoutePoint](A3D_GetRoutePoint-es): Lee un punto de una ruta.
- [A3D_GetRoutePointCount](A3D_GetRoutePointCount-es): Cantidad de puntos de una ruta, desde su inicio hasta su final.
