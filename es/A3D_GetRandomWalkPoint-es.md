[English](A3D_GetRandomWalkPoint) | **Español** | [Português](A3D_GetRandomWalkPoint-pt-BR) | [Русский](A3D_GetRandomWalkPoint-ru)

Encuentra un punto aleatorio de la malla de navegación dentro de un radio, al que se puede llegar caminando desde el centro, como el próximo lugar por el que pasea un actor.

```pawn
native bool:A3D_GetRandomWalkPoint(
    Float:x,
    Float:y,
    Float:z,
    Float:radius,
    &Float:walkX,
    &Float:walkY,
    &Float:walkZ
);
```

## Parámetros

| Parámetro | Descripción |
| --- | --- |
| `Float:x` | Centro en el eje X. |
| `Float:y` | Centro en el eje Y. |
| `Float:z` | Centro en el eje Z. |
| `Float:radius` | Distancia desde el centro, en metros. |
| `&Float:walkX` | Punto encontrado en el eje X. |
| `&Float:walkY` | Punto encontrado en el eje Y. |
| `&Float:walkZ` | Punto encontrado en el eje Z. |

## Devuelve

- `true` si se encontró un punto.
- `false` si el centro está fuera de la malla o si no hay malla de navegación.

## Observaciones

Al punto se puede llegar caminando desde el centro, así que nunca está detrás de una pared sin rodeo posible, en un tejado ni en un patio cerrado. Los puntos se reparten por el área transitable dentro del radio.

## Ejemplo

Deja un pickup en un lugar aleatorio al que un jugador puede llegar caminando.

```pawn
stock DropLoot(modelid, Float:x, Float:y, Float:z, Float:radius) {
    new
        Float:lootX,
        Float:lootY,
        Float:lootZ
    ;

    if (!A3D_GetRandomWalkPoint(x, y, z, radius, lootX, lootY, lootZ)) {
        return -1;
    }

    return CreatePickup(modelid, 1, lootX, lootY, lootZ + 0.5);
}
```

## Relacionado

- [A3D_GetNearestWalkPoint](A3D_GetNearestWalkPoint-es): Encuentra el punto más cercano de la malla de navegación, donde puede estar de pie un peatón.
- [A3D_FindRoute](A3D_FindRoute-es): Encuentra la mejor ruta entre dos puntos por los caminos del juego.
