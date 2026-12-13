[English](A3D_GetReflection) | **Español** | [Português](A3D_GetReflection-pt-BR) | [Русский](A3D_GetReflection-ru)

Encuentra la dirección que toma algo después de rebotar en una superficie, como una bala que rebota.

```pawn
native bool:A3D_GetReflection(
    Float:directionX,
    Float:directionY,
    Float:directionZ,
    Float:normalX,
    Float:normalY,
    Float:normalZ,
    &Float:x,
    &Float:y,
    &Float:z
);
```

## Parámetros

| Parámetro | Descripción |
| --- | --- |
| `Float:directionX` | Dirección antes del rebote, en el eje X. |
| `Float:directionY` | Dirección en el eje Y. |
| `Float:directionZ` | Dirección en el eje Z. |
| `Float:normalX` | Normal de la superficie en el eje X. |
| `Float:normalY` | Normal en el eje Y. |
| `Float:normalZ` | Normal en el eje Z. |
| `&Float:x` | Dirección después del rebote en el eje X, con la misma longitud que antes. |
| `&Float:y` | Dirección en el eje Y. |
| `&Float:z` | Dirección en el eje Z. |

## Devuelve

- `true` si se escribió la dirección.
- `false` si la normal no tiene longitud.

## Observaciones

La dirección se refleja en la superficie: la parte a lo largo de la normal se invierte y la parte a lo largo de la superficie se mantiene. Su longitud también se mantiene, así que una velocidad se refleja en la velocidad que tendría tras un rebote perfecto.

## Ejemplo

Sigue una bala que rebota una vez en el mapa.

```pawn
stock bool:GetRicochetEnd(
    Float:x,
    Float:y,
    Float:z,
    Float:directionX,
    Float:directionY,
    Float:directionZ,
    &Float:endX,
    &Float:endY,
    &Float:endZ
) {
    new
        Float:hitX,
        Float:hitY,
        Float:hitZ,
        Float:normalX,
        Float:normalY,
        Float:normalZ,
        Float:bounceX,
        Float:bounceY,
        Float:bounceZ
    ;

    if (!A3D_RayCastNormal(
        x,
        y,
        z,

        x + directionX * 100.0,
        y + directionY * 100.0,
        z + directionZ * 100.0,

        hitX,
        hitY,
        hitZ,

        normalX,
        normalY,
        normalZ,

        .flags = A3D_COLLIDE_MAP
    )) {
        return false;
    }

    A3D_GetReflection(
        directionX,
        directionY,
        directionZ,

        normalX,
        normalY,
        normalZ,

        bounceX,
        bounceY,
        bounceZ
    );

    return A3D_RayCast(
        hitX,
        hitY,
        hitZ,

        hitX + bounceX * 50.0,
        hitY + bounceY * 50.0,
        hitZ + bounceZ * 50.0,

        endX,
        endY,
        endZ
    );
}
```

## Relacionado

- [A3D_RayCastNormal](A3D_RayCastNormal-es): Encuentra lo primero que toca un segmento y la dirección hacia la que mira su superficie en ese punto.
- [A3D_GetSurfaceRotation](A3D_GetSurfaceRotation-es): Encuentra la rotación que apoya un objeto sobre una superficie, como una caja en una pendiente.
