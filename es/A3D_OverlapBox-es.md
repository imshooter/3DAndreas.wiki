[English](A3D_OverlapBox) | **Español** | [Português](A3D_OverlapBox-pt-BR) | [Русский](A3D_OverlapBox-ru)

Encuentra todo lo que solapa una caja, como el espacio que necesita un vehículo o un objeto.

```pawn
native A3D_OverlapBox(
    Float:sizeX,
    Float:sizeY,
    Float:sizeZ,
    Float:x,
    Float:y,
    Float:z,
    Float:rx,
    Float:ry,
    Float:rz,
    A3D_HIT:types[],
    hitids[],
    size = sizeof (hitids),
    worldid = -1,
    A3D_COLLIDE:flags = A3D_COLLIDE_ALL,
    interiorid = -1
);
```

## Parámetros

| Parámetro | Descripción | Por defecto |
| --- | --- | --- |
| `Float:sizeX` | Tamaño en el eje X. |  |
| `Float:sizeY` | Tamaño en el eje Y. |  |
| `Float:sizeZ` | Tamaño en el eje Z. |  |
| `Float:x` | Centro en el eje X. |  |
| `Float:y` | Centro en el eje Y. |  |
| `Float:z` | Centro en el eje Z. |  |
| `Float:rx` | Rotación en el eje X. |  |
| `Float:ry` | Rotación en el eje Y. |  |
| `Float:rz` | Rotación en el eje Z. |  |
| `A3D_HIT:types[]` | Qué es cada cosa encontrada. |  |
| `hitids[]` | Cuál es cada cosa encontrada, como el `hitid` de `A3D_RayCast`. |  |
| `size` | Espacio en cada array. | `sizeof (hitids)` |
| `worldid` | Mundo virtual en el que buscar, o `-1` para todos los mundos. | `-1` |
| `A3D_COLLIDE:flags` | Lo que se puede encontrar. | `A3D_COLLIDE_ALL` |
| `interiorid` | Interior al que se aplica, o `-1` para todos los interiores. | `-1` |

## Devuelve

- La cantidad de cosas escritas.

## Observaciones

La caja se centra en la posición y se gira con la rotación, como un objeto. Una caja apoyada en el suelo lo solapa, así que levántala unos centímetros o deja `A3D_COLLIDE_MAP` fuera de los flags cuando el suelo no importa. Todo lo demás funciona como en [A3D_OverlapSphere](A3D_OverlapSphere-es).

## Ejemplo

Dice si una plaza de estacionamiento está libre antes de crear un vehículo en ella.

```pawn
stock bool:IsSpaceFree(modelid, Float:x, Float:y, Float:z, Float:angle) {
    new
        Float:sizeX,
        Float:sizeY,
        Float:sizeZ,
        A3D_HIT:types[1],
        hitids[1]
    ;

    GetVehicleModelInfo(modelid, VEHICLE_MODEL_INFO_SIZE, sizeX, sizeY, sizeZ);

    return A3D_OverlapBox(
        sizeX,
        sizeY,
        sizeZ,

        x,
        y,
        z + 0.1,

        0.0,
        0.0,
        angle,

        types,
        hitids,

        .flags = A3D_COLLIDE_ALL & ~A3D_COLLIDE_MAP
    ) == 0;
}
```

## Relacionado

- [A3D_OverlapSphere](A3D_OverlapSphere-es): Encuentra todo lo que solapa una esfera.
- [A3D_OverlapModel](A3D_OverlapModel-es): Encuentra todo lo que solaparía un modelo en una posición, como antes de colocar un objeto.
- [A3D_IsModelColliding](A3D_IsModelColliding-es): Si un modelo tocaría algo en una posición.
