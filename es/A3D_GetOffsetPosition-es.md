[English](A3D_GetOffsetPosition) | **Español** | [Português](A3D_GetOffsetPosition-pt-BR) | [Русский](A3D_GetOffsetPosition-ru)

Encuentra dónde queda en el mundo un punto dado respecto a un objeto, como un lugar sobre una mesa o el final de una rampa.

El desplazamiento sigue los ejes del objeto, que giran con él.

```pawn
native bool:A3D_GetOffsetPosition(
    Float:x,
    Float:y,
    Float:z,
    Float:rx,
    Float:ry,
    Float:rz,
    Float:offsetX,
    Float:offsetY,
    Float:offsetZ,
    &Float:worldX,
    &Float:worldY,
    &Float:worldZ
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
| `Float:offsetX` | Desplazamiento a lo largo del eje X del objeto. |
| `Float:offsetY` | Desplazamiento a lo largo de su eje Y. |
| `Float:offsetZ` | Desplazamiento a lo largo de su eje Z. |
| `&Float:worldX` | El punto en el mundo, en el eje X. |
| `&Float:worldY` | El punto en el eje Y. |
| `&Float:worldZ` | El punto en el eje Z. |

## Devuelve

- `true` si se escribió el punto.

## Observaciones

El desplazamiento se da a lo largo de los ejes del objeto, que giran con él: X hacia su derecha, Y hacia su frente y Z hacia arriba, como los tiene un objeto sin rotación. El resultado es el lugar en el mundo, el mismo que usaría `AttachObjectToObject` para ese desplazamiento.

## Ejemplo

Coloca cuatro sillas alrededor de una mesa, esté como esté girada la mesa.

```pawn
stock SeatChairs(Float:x, Float:y, Float:z, Float:angle) {
    static const Float:gSeats[4][2] = {
        { 0.0, 1.0 },
        { 0.0, -1.0 },
        { 1.0, 0.0 },
        { -1.0, 0.0 }
    };

    new
        Float:seatX,
        Float:seatY,
        Float:seatZ
    ;

    for (new i; i != sizeof (gSeats); ++i) {
        A3D_GetOffsetPosition(
            x,
            y,
            z,

            0.0,
            0.0,
            angle,
            gSeats[i][0],
            gSeats[i][1],
            0.0,

            seatX,
            seatY,
            seatZ
        );
        CreateObject(1720, seatX, seatY, seatZ, 0.0, 0.0, angle);
    }
}
```

## Relacionado

- [A3D_GetPositionOffset](A3D_GetPositionOffset-es): Encuentra dónde queda un punto del mundo respecto a un objeto, lo inverso de `A3D_GetOffsetPosition`.
- [A3D_GetOffsetRotation](A3D_GetOffsetRotation-es): Encuentra la rotación en el mundo de algo girado respecto a un objeto, como un objeto acoplado a otro.
- [A3D_GetVehicleOffsetPosition](A3D_GetVehicleOffsetPosition-es): Encuentra dónde queda en el mundo un punto dado respecto a un vehículo, tal como está colocado e inclinado ahora.
