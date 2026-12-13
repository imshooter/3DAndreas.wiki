[English](A3D_CreateBox) | **Español** | [Português](A3D_CreateBox-pt-BR) | [Русский](A3D_CreateBox-ru)

Crea un objeto con física móvil con forma de caja.

```pawn
native Physic:A3D_CreateBox(
    modelid,
    Float:sizeX,
    Float:sizeY,
    Float:sizeZ,
    Float:x,
    Float:y,
    Float:z,
    Float:rx = 0.0,
    Float:ry = 0.0,
    Float:rz = 0.0,
    Float:mass = 1.0,
    worldid = -1,
    interiorid = -1
);
```

## Parámetros

| Parámetro | Descripción | Por defecto |
| --- | --- | --- |
| `modelid` | Modelo que se muestra, o `-1` para ninguno. |  |
| `Float:sizeX` | Tamaño en el eje X. |  |
| `Float:sizeY` | Tamaño en el eje Y. |  |
| `Float:sizeZ` | Tamaño en el eje Z. |  |
| `Float:x` | Posición en el eje X. |  |
| `Float:y` | Posición en el eje Y. |  |
| `Float:z` | Posición en el eje Z. |  |
| `Float:rx` | Rotación en el eje X. | `0.0` |
| `Float:ry` | Rotación en el eje Y. | `0.0` |
| `Float:rz` | Rotación en el eje Z. | `0.0` |
| `Float:mass` | Masa en kilogramos. | `1.0` |
| `worldid` | Mundo virtual en el que choca, o `-1` para todos los mundos. | `-1` |
| `interiorid` | Interior al que pertenece, o `-1` para todos los interiores. | `-1` |

## Devuelve

- El objeto con física.
- `INVALID_PHYSIC_ID` si un tamaño no es positivo o si el mundo está lleno.

## Observaciones

Los tamaños son longitudes completas a lo largo de los ejes de la caja, no la mitad. La caja se centra en la posición, mientras que un modelo se dibuja alrededor de su propio origen. Un modelo cuya colisión no está centrada en su origen, como uno con el origen en la base, encaja mejor con [A3D_CreateObject](A3D_CreateObject-es).

Una caja cuesta menos que un objeto con forma de modelo, y se desliza y se vuelca igual que uno. La superficie de una caja es `0`. Todo lo demás funciona como en [A3D_CreateObject](A3D_CreateObject-es).

## Ejemplo

Crea una caja del tamaño de un modelo, a partir de la caja que le da el juego.

```pawn
stock Physic:CreateModelBox(modelid, Float:x, Float:y, Float:z, Float:angle, Float:mass) {
    new
        Float:minX,
        Float:minY,
        Float:minZ,
        Float:maxX,
        Float:maxY,
        Float:maxZ
    ;

    if (!A3D_GetModelBoundingBox(modelid, minX, minY, minZ, maxX, maxY, maxZ)) {
        return INVALID_PHYSIC_ID;
    }

    return A3D_CreateBox(
        modelid,

        maxX - minX,
        maxY - minY,
        maxZ - minZ,

        x,
        y,
        z,

        0.0,
        0.0,
        angle,
        mass
    );
}
```

## Relacionado

- [A3D_CreateObject](A3D_CreateObject-es): Crea un objeto con física móvil con la forma de la colisión de un modelo, o como lo describe `models.json`.
- [A3D_CreateSphere](A3D_CreateSphere-es): Crea un objeto con física móvil con forma de esfera.
- [A3D_GetModelBoundingBox](A3D_GetModelBoundingBox-es): Encuentra la caja que contiene un modelo, alrededor de su posición.
- [A3D_CreateStaticBox](A3D_CreateStaticBox-es): Crea una caja invisible que nunca se mueve, como una pared o un suelo.
