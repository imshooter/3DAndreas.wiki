[English](A3D_GetPositionOffset) | **Español** | [Português](A3D_GetPositionOffset-pt-BR) | [Русский](A3D_GetPositionOffset-ru)

Encuentra dónde queda un punto del mundo respecto a un objeto, lo inverso de `A3D_GetOffsetPosition`.

```pawn
native bool:A3D_GetPositionOffset(
    Float:x,
    Float:y,
    Float:z,
    Float:rx,
    Float:ry,
    Float:rz,
    Float:worldX,
    Float:worldY,
    Float:worldZ,
    &Float:offsetX,
    &Float:offsetY,
    &Float:offsetZ
);
```

## Parámetros

| Parámetro | Descripción |
| --- | --- |
| `Float:x` | Posición del objeto en el eje X. |
| `Float:y` | Posición en el eje Y. |
| `Float:z` | Posición en el eje Z. |
| `Float:rx` | Rotación del objeto en el eje X. |
| `Float:ry` | Rotación en el eje Y. |
| `Float:rz` | Rotación en el eje Z. |
| `Float:worldX` | Punto del mundo en el eje X. |
| `Float:worldY` | Punto en el eje Y. |
| `Float:worldZ` | Punto en el eje Z. |
| `&Float:offsetX` | Desplazamiento a lo largo del eje X del objeto. |
| `&Float:offsetY` | Desplazamiento a lo largo de su eje Y. |
| `&Float:offsetZ` | Desplazamiento a lo largo de su eje Z. |

## Devuelve

- `true` si se escribió el desplazamiento.

## Observaciones

Lo inverso de [A3D_GetOffsetPosition](A3D_GetOffsetPosition-es): dónde queda un punto del mundo a lo largo de los ejes de un objeto.

## Ejemplo

Dice si un jugador está delante de un cajero automático, mirando su pantalla.

```pawn
stock bool:IsAtCashMachine(playerid, Float:x, Float:y, Float:z, Float:angle) {
    new
        Float:playerX,
        Float:playerY,
        Float:playerZ,
        Float:offsetX,
        Float:offsetY,
        Float:offsetZ
    ;

    GetPlayerPos(playerid, playerX, playerY, playerZ);
    A3D_GetPositionOffset(
        x,
        y,
        z,

        0.0,
        0.0,
        angle,

        playerX,
        playerY,
        playerZ,

        offsetX,
        offsetY,
        offsetZ
    );

    return offsetY > 0.3 && offsetY < 1.5 && floatabs(offsetX) < 0.5;
}
```

## Relacionado

- [A3D_GetOffsetPosition](A3D_GetOffsetPosition-es): Encuentra dónde queda en el mundo un punto dado respecto a un objeto, como un lugar sobre una mesa o el final de una rampa.
- [A3D_GetVehiclePositionOffset](A3D_GetVehiclePositionOffset-es): Encuentra dónde queda un punto del mundo respecto a un vehículo, como si un jugador está detrás de él.
