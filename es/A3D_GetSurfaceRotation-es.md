[English](A3D_GetSurfaceRotation) | **Español** | [Português](A3D_GetSurfaceRotation-pt-BR) | [Русский](A3D_GetSurfaceRotation-ru)

Encuentra la rotación que apoya un objeto sobre una superficie, como una caja en una pendiente.

Primero el objeto gira `heading` alrededor de su propio eje vertical, como ángulo de orientación, y después su eje vertical sigue a la normal. `A3D_RayCastNormal` da la normal de una superficie.

```pawn
native bool:A3D_GetSurfaceRotation(
    Float:normalX,
    Float:normalY,
    Float:normalZ,
    &Float:rx,
    &Float:ry,
    &Float:rz,
    Float:heading = 0.0
);
```

## Parámetros

| Parámetro | Descripción | Por defecto |
| --- | --- | --- |
| `Float:normalX` | Normal de la superficie en el eje X. |  |
| `Float:normalY` | Normal en el eje Y. |  |
| `Float:normalZ` | Normal en el eje Z. |  |
| `&Float:rx` | Rotación en el eje X. |  |
| `&Float:ry` | Rotación en el eje Y. |  |
| `&Float:rz` | Rotación en el eje Z. |  |
| `Float:heading` | Ángulo de orientación del objeto, en grados. | `0.0` |

## Devuelve

- `true` si se escribió la rotación.
- `false` si la normal no tiene longitud.

## Observaciones

Primero el objeto gira `heading` alrededor de su eje vertical, como ángulo de orientación, y después su eje vertical se inclina hacia la normal por el camino más corto. En suelo plano, el resultado es `0.0`, `0.0` y la orientación. En una pendiente, el objeto se inclina con el suelo y sigue mirando hacia la orientación lo más posible.

## Ejemplo

Coloca una caja en el suelo bajo un punto, inclinada según la pendiente.

```pawn
stock PlaceCrate(Float:x, Float:y, Float:z, Float:heading) {
    new
        Float:hitX,
        Float:hitY,
        Float:hitZ,
        Float:normalX,
        Float:normalY,
        Float:normalZ,
        Float:rx,
        Float:ry,
        Float:rz
    ;

    if (!A3D_RayCastNormal(
        x,
        y,
        z,

        x,
        y,
        z - 50.0,

        hitX,
        hitY,
        hitZ,

        normalX,
        normalY,
        normalZ,

        .flags = A3D_COLLIDE_MAP
    )) {
        return INVALID_OBJECT_ID;
    }

    A3D_GetSurfaceRotation(normalX, normalY, normalZ, rx, ry, rz, heading);

    return CreateObject(
        1271,

        hitX + normalX * 0.35,
        hitY + normalY * 0.35,
        hitZ + normalZ * 0.35,

        rx,
        ry,
        rz
    );
}
```

## Relacionado

- [A3D_RayCastNormal](A3D_RayCastNormal-es): Encuentra lo primero que toca un segmento y la dirección hacia la que mira su superficie en ese punto.
- [A3D_GetLookRotation](A3D_GetLookRotation-es): Encuentra la rotación que gira el frente de un objeto, su eje Y, hacia un punto, como una cámara o una torreta.
- [A3D_SetRotation](A3D_SetRotation-es): Gira un objeto con física a una rotación nueva al instante.
