[English](A3D_GetVehicleOffsetPosition) | **Español** | [Português](A3D_GetVehicleOffsetPosition-pt-BR) | [Русский](A3D_GetVehicleOffsetPosition-ru)

Encuentra dónde queda en el mundo un punto dado respecto a un vehículo, tal como está colocado e inclinado ahora.

X apunta a la derecha del vehículo, Y hacia su frente y Z hacia arriba.

```pawn
native bool:A3D_GetVehicleOffsetPosition(
    vehicleid,
    Float:offsetX,
    Float:offsetY,
    Float:offsetZ,
    &Float:x,
    &Float:y,
    &Float:z
);
```

## Parámetros

| Parámetro | Descripción |
| --- | --- |
| `vehicleid` | Vehículo al que pertenece el desplazamiento. |
| `Float:offsetX` | Desplazamiento a lo largo del eje X del vehículo. |
| `Float:offsetY` | Desplazamiento a lo largo de su eje Y. |
| `Float:offsetZ` | Desplazamiento a lo largo de su eje Z. |
| `&Float:x` | El punto en el mundo, en el eje X. |
| `&Float:y` | El punto en el eje Y. |
| `&Float:z` | El punto en el eje Z. |

## Devuelve

- `true` si se escribió el punto.
- `false` si no existe ese vehículo.

## Observaciones

El vehículo se toma donde el servidor lo conoce ahora, con toda su rotación, así que el desplazamiento sigue al vehículo en las pendientes y cuando vuelca. X apunta a la derecha del vehículo, Y hacia su frente y Z hacia arriba, desde el centro del modelo.

## Ejemplo

Deja caer una caja medio metro detrás del maletero de un vehículo.

```pawn
stock DropBehind(vehicleid) {
    new
        Float:sizeX,
        Float:sizeY,
        Float:sizeZ,
        Float:x,
        Float:y,
        Float:z
    ;

    GetVehicleModelInfo(GetVehicleModel(vehicleid), VEHICLE_MODEL_INFO_SIZE, sizeX, sizeY, sizeZ);

    if (!A3D_GetVehicleOffsetPosition(vehicleid, 0.0, -sizeY / 2.0 - 0.5, 0.0, x, y, z)) {
        return;
    }

    A3D_CreateObject(1271, x, y, z, 0.0, 0.0, 0.0, 20.0);
}
```

## Relacionado

- [A3D_GetVehiclePositionOffset](A3D_GetVehiclePositionOffset-es): Encuentra dónde queda un punto del mundo respecto a un vehículo, como si un jugador está detrás de él.
- [A3D_GetVehiclePartPosition](A3D_GetVehiclePartPosition-es): Encuentra dónde está en el mundo una parte de un vehículo, como el maletero para que un jugador lo abra o la tapa del depósito para repostar.
- [A3D_GetOffsetPosition](A3D_GetOffsetPosition-es): Encuentra dónde queda en el mundo un punto dado respecto a un objeto, como un lugar sobre una mesa o el final de una rampa.
