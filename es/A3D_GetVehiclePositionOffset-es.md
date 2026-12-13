[English](A3D_GetVehiclePositionOffset) | **Español** | [Português](A3D_GetVehiclePositionOffset-pt-BR) | [Русский](A3D_GetVehiclePositionOffset-ru)

Encuentra dónde queda un punto del mundo respecto a un vehículo, como si un jugador está detrás de él.

```pawn
native bool:A3D_GetVehiclePositionOffset(
    vehicleid,
    Float:x,
    Float:y,
    Float:z,
    &Float:offsetX,
    &Float:offsetY,
    &Float:offsetZ
);
```

## Parámetros

| Parámetro | Descripción |
| --- | --- |
| `vehicleid` | Vehículo desde el que se mide. |
| `Float:x` | Punto del mundo en el eje X. |
| `Float:y` | Punto en el eje Y. |
| `Float:z` | Punto en el eje Z. |
| `&Float:offsetX` | Desplazamiento a lo largo del eje X del vehículo, positivo hacia su derecha. |
| `&Float:offsetY` | Desplazamiento a lo largo de su eje Y, positivo hacia su frente. |
| `&Float:offsetZ` | Desplazamiento a lo largo de su eje Z, positivo hacia arriba. |

## Devuelve

- `true` si se escribió el desplazamiento.
- `false` si no existe ese vehículo.

## Observaciones

Lo inverso de [A3D_GetVehicleOffsetPosition](A3D_GetVehicleOffsetPosition-es). El signo de cada parte indica el lado: una Y negativa queda detrás del centro y una X negativa, a la izquierda.

## Ejemplo

Dice si un jugador está detrás de un vehículo, cerca de él.

```pawn
stock bool:IsBehindVehicle(playerid, vehicleid) {
    new
        Float:x,
        Float:y,
        Float:z,
        Float:offsetX,
        Float:offsetY,
        Float:offsetZ,
        Float:sizeX,
        Float:sizeY,
        Float:sizeZ
    ;

    GetPlayerPos(playerid, x, y, z);

    if (!A3D_GetVehiclePositionOffset(vehicleid, x, y, z, offsetX, offsetY, offsetZ)) {
        return false;
    }

    GetVehicleModelInfo(GetVehicleModel(vehicleid), VEHICLE_MODEL_INFO_SIZE, sizeX, sizeY, sizeZ);

    return offsetY < -sizeY / 2.0
        && offsetY > -sizeY / 2.0 - 1.5
        && floatabs(offsetX) < sizeX / 2.0;
}
```

## Relacionado

- [A3D_GetVehicleOffsetPosition](A3D_GetVehicleOffsetPosition-es): Encuentra dónde queda en el mundo un punto dado respecto a un vehículo, tal como está colocado e inclinado ahora.
- [A3D_GetPositionOffset](A3D_GetPositionOffset-es): Encuentra dónde queda un punto del mundo respecto a un objeto, lo inverso de `A3D_GetOffsetPosition`.
