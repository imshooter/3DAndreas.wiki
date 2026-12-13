[English](A3D_GetRouteLength) | **Español** | [Português](A3D_GetRouteLength-pt-BR) | [Русский](A3D_GetRouteLength-ru)

Longitud de una ruta, en metros.

```pawn
native Float:A3D_GetRouteLength(Route:routeid);
```

## Parámetros

| Parámetro | Descripción |
| --- | --- |
| `Route:routeid` | Ruta que se mide. |

## Devuelve

- La longitud.
- `0.0` si la ruta no existe.

## Observaciones

La longitud va a lo largo de los caminos, desde donde el inicio se une a ellos hasta donde se une el final, con las caminatas sobre la [malla de navegación](Navigation-Mesh-es) en ambos extremos cuando las hay. Se mide en tres dimensiones, así que una subida cuenta.

## Ejemplo

Calcula el precio de un viaje en taxi según la longitud de la carretera.

```pawn
stock TaxiFare(Route:routeid) {
    return 50 + floatround(A3D_GetRouteLength(routeid) / 100.0) * 5;
}
```

## Relacionado

- [A3D_GetRouteTime](A3D_GetRouteTime-es): Tiempo que lleva una ruta, en segundos.
- [A3D_MeasureRoute](A3D_MeasureRoute-es): Mide la mejor ruta entre dos puntos sin guardarla, lo que es más rápido que encontrarla.
- [A3D_GetRouteProgress](A3D_GetRouteProgress-es): Encuentra dónde está un punto a lo largo de una ruta: la distancia que falta, la distancia a la ruta y el próximo giro.
