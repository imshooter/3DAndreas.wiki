[English](A3D_FindNearestByRoute) | **Español** | [Português](A3D_FindNearestByRoute-pt-BR) | [Русский](A3D_FindNearestByRoute-ru)

Encuentra a cuál de varios puntos llega primero la mejor ruta desde un punto, como el hospital más cercano por carretera y no en línea recta.

Todos los puntos se ponderan en una sola búsqueda, que tarda más o menos lo que unas pocas rutas.

```pawn
native A3D_FindNearestByRoute(
    Float:x,
    Float:y,
    Float:z,
    const Float:targetX[],
    const Float:targetY[],
    const Float:targetZ[],
    count = sizeof (targetX),
    A3D_ROUTE:type = A3D_ROUTE_FASTEST,
    Float:heading = -1.0,
    Float:reach = 300.0
);
```

## Parámetros

| Parámetro | Descripción | Por defecto |
| --- | --- | --- |
| `Float:x` | Inicio en el eje X. |  |
| `Float:y` | Inicio en el eje Y. |  |
| `Float:z` | Inicio en el eje Z. |  |
| `const Float:targetX[]` | Puntos en el eje X. |  |
| `const Float:targetY[]` | Puntos en el eje Y. |  |
| `const Float:targetZ[]` | Puntos en el eje Z. |  |
| `count` | Cantidad de puntos. | `sizeof (targetX)` |
| `A3D_ROUTE:type` | Cómo ponderan las rutas los caminos. | `A3D_ROUTE_FASTEST` |
| `Float:heading` | Dirección a la que mira el vehículo al inicio, o `-1.0` para ninguna. | `-1.0` |
| `Float:reach` | A qué distancia de cada punto buscar un camino, en metros. | `300.0` |

## Devuelve

- El índice del punto al que se llega primero.
- `-1` si no se puede llegar a ninguno.

## Observaciones

El lugar más cercano en línea recta muchas veces no es el más cercano por carretera. Al otro lado de un río, una autopista o una colina, la carretera puede dar un gran rodeo. Una sola búsqueda pondera todos los lugares a la vez, en más o menos el tiempo de unas pocas rutas, mucho menos que medir cada lugar.

Cada lugar va a la carretera más cercana dentro de `reach`. Un lugar sin carretera a su alcance queda fuera.

## Ejemplo

Encuentra el hospital más cercano a un punto por carretera.

```pawn
static const Float:gHospitals[][3] = {
    { 1172.0, -1323.0, 15.4 },
    { 2034.0, -1405.0, 17.2 },
    { -2655.0, 639.0, 14.5 },
    { 1607.0, 1818.0, 10.8 }
};

stock NearestHospital(Float:x, Float:y, Float:z) {
    new
        Float:hospitalX[sizeof (gHospitals)],
        Float:hospitalY[sizeof (gHospitals)],
        Float:hospitalZ[sizeof (gHospitals)]
    ;

    for (new index; index != sizeof (gHospitals); ++index) {
        hospitalX[index] = gHospitals[index][0];
        hospitalY[index] = gHospitals[index][1];
        hospitalZ[index] = gHospitals[index][2];
    }

    return A3D_FindNearestByRoute(x, y, z, hospitalX, hospitalY, hospitalZ);
}
```

## Relacionado

- [A3D_MeasureRoute](A3D_MeasureRoute-es): Mide la mejor ruta entre dos puntos sin guardarla, lo que es más rápido que encontrarla.
- [A3D_FindRoute](A3D_FindRoute-es): Encuentra la mejor ruta entre dos puntos por los caminos del juego.
