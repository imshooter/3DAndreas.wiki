[English](A3D_RayCastAll) | **Español** | [Português](A3D_RayCastAll-pt-BR) | [Русский](A3D_RayCastAll-ru)

Encuentra todo lo que toca un segmento, primero lo más cercano.

Un modelo que el segmento atraviesa se toca donde entra y donde sale.

```pawn
native A3D_RayCastAll(
    Float:startX,
    Float:startY,
    Float:startZ,
    Float:endX,
    Float:endY,
    Float:endZ,
    Float:x[],
    Float:y[],
    Float:z[],
    A3D_HIT:types[],
    hitids[],
    materials[],
    size = sizeof (x),
    worldid = -1,
    A3D_COLLIDE:flags = A3D_COLLIDE_ALL,
    interiorid = -1
);
```

## Parámetros

| Parámetro | Descripción | Por defecto |
| --- | --- | --- |
| `Float:startX` | Inicio del segmento en el eje X. |  |
| `Float:startY` | Inicio en el eje Y. |  |
| `Float:startZ` | Inicio en el eje Z. |  |
| `Float:endX` | Final del segmento en el eje X. |  |
| `Float:endY` | Final en el eje Y. |  |
| `Float:endZ` | Final en el eje Z. |  |
| `Float:x[]` | Puntos tocados en el eje X. |  |
| `Float:y[]` | Puntos tocados en el eje Y. |  |
| `Float:z[]` | Puntos tocados en el eje Z. |  |
| `A3D_HIT:types[]` | Qué tocó cada punto. |  |
| `hitids[]` | Cuál tocó cada punto, como el `hitid` de `A3D_RayCast`. |  |
| `materials[]` | Superficie del juego en cada punto. |  |
| `size` | Espacio en cada array. | `sizeof (x)` |
| `worldid` | Mundo virtual en el que buscar, o `-1` para todos los mundos. | `-1` |
| `A3D_COLLIDE:flags` | Lo que puede tocar el segmento. | `A3D_COLLIDE_ALL` |
| `interiorid` | Interior al que se aplica, o `-1` para todos los interiores. | `-1` |

## Devuelve

- La cantidad de puntos escritos.

## Observaciones

Se escriben todos los impactos a lo largo del segmento, primero los más cercanos, hasta que se llenan los arrays. Un modelo que el segmento atraviesa da dos impactos, uno donde entra y otro donde sale. Con `A3D_COLLIDE_WATER`, el lugar donde el segmento cruza el agua es uno de los impactos.

El valor de retorno cuenta los impactos escritos, así que un array lleno puede significar que quedaron impactos fuera. Los seis arrays tienen que tener `size` celdas cada uno.

## Ejemplo

Cuenta las paredes del mapa entre dos puntos, como las atravesaría un disparo.

```pawn
stock CountWalls(Float:x1, Float:y1, Float:z1, Float:x2, Float:y2, Float:z2) {
    new
        Float:x[16],
        Float:y[16],
        Float:z[16],
        A3D_HIT:types[16],
        hitids[16],
        materials[16]
    ;

    new const
        count = A3D_RayCastAll(
            x1,
            y1,
            z1,

            x2,
            y2,
            z2,

            x,
            y,
            z,

            types,
            hitids,
            materials,

            .flags = A3D_COLLIDE_MAP
        )
    ;

    return (count + 1) / 2;
}
```

## Relacionado

- [A3D_RayCast](A3D_RayCast-es): Encuentra lo primero que toca un segmento entre dos puntos.
- [A3D_OverlapSphere](A3D_OverlapSphere-es): Encuentra todo lo que solapa una esfera.
