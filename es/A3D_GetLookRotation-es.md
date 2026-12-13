[English](A3D_GetLookRotation) | **Español** | [Português](A3D_GetLookRotation-pt-BR) | [Русский](A3D_GetLookRotation-ru)

Encuentra la rotación que gira el frente de un objeto, su eje Y, hacia un punto, como una cámara o una torreta.

```pawn
native bool:A3D_GetLookRotation(
    Float:x,
    Float:y,
    Float:z,
    Float:targetX,
    Float:targetY,
    Float:targetZ,
    &Float:rx,
    &Float:ry,
    &Float:rz
);
```

## Parámetros

| Parámetro | Descripción |
| --- | --- |
| `Float:x` | Posición del objeto en el eje X. |
| `Float:y` | Posición en el eje Y. |
| `Float:z` | Posición en el eje Z. |
| `Float:targetX` | Punto al que mirar, en el eje X. |
| `Float:targetY` | Punto en el eje Y. |
| `Float:targetZ` | Punto en el eje Z. |
| `&Float:rx` | Rotación en el eje X. |
| `&Float:ry` | Rotación en el eje Y. |
| `&Float:rz` | Rotación en el eje Z. |

## Devuelve

- `true` si se escribió la rotación.
- `false` si los dos puntos son el mismo.

## Observaciones

El frente de un objeto es su eje Y, hacia donde mira sin rotación. El resultado inclina el frente hacia arriba o hacia abajo, hacia el punto, y después lo gira hacia el rumbo del punto, sin alabeo, como gira una cámara sobre un soporte.

## Ejemplo

Una cámara de seguridad que sigue a un jugador.

```pawn
forward @Camera_Follow(objectid, playerid);
public @Camera_Follow(objectid, playerid) {
    new
        Float:x,
        Float:y,
        Float:z,
        Float:cameraX,
        Float:cameraY,
        Float:cameraZ,
        Float:rx,
        Float:ry,
        Float:rz
    ;

    GetPlayerPos(playerid, x, y, z);
    GetObjectPos(objectid, cameraX, cameraY, cameraZ);

    if (A3D_GetLookRotation(cameraX, cameraY, cameraZ, x, y, z, rx, ry, rz)) {
        SetObjectRot(objectid, rx, ry, rz);
    }

    return 1;
}
```

## Relacionado

- [A3D_GetSurfaceRotation](A3D_GetSurfaceRotation-es): Encuentra la rotación que apoya un objeto sobre una superficie, como una caja en una pendiente.
- [A3D_GetOffsetRotation](A3D_GetOffsetRotation-es): Encuentra la rotación en el mundo de algo girado respecto a un objeto, como un objeto acoplado a otro.
