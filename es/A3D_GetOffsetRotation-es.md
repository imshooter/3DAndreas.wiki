[English](A3D_GetOffsetRotation) | **Español** | [Português](A3D_GetOffsetRotation-pt-BR) | [Русский](A3D_GetOffsetRotation-ru)

Encuentra la rotación en el mundo de algo girado respecto a un objeto, como un objeto acoplado a otro.

```pawn
native bool:A3D_GetOffsetRotation(
    Float:rx,
    Float:ry,
    Float:rz,
    Float:offsetRX,
    Float:offsetRY,
    Float:offsetRZ,
    &Float:worldRX,
    &Float:worldRY,
    &Float:worldRZ
);
```

## Parámetros

| Parámetro | Descripción |
| --- | --- |
| `Float:rx` | Rotación del objeto en el eje X. |
| `Float:ry` | Rotación en el eje Y. |
| `Float:rz` | Rotación en el eje Z. |
| `Float:offsetRX` | Rotación respecto al objeto, en el eje X. |
| `Float:offsetRY` | Rotación relativa en el eje Y. |
| `Float:offsetRZ` | Rotación relativa en el eje Z. |
| `&Float:worldRX` | Rotación en el mundo, en el eje X. |
| `&Float:worldRY` | Rotación en el eje Y. |
| `&Float:worldRZ` | Rotación en el eje Z. |

## Devuelve

- `true` si se escribió la rotación.

## Observaciones

La rotación relativa se aplica en el sistema de referencia del objeto, como gira un objeto acoplado junto con aquello a lo que está acoplado. Junto con [A3D_GetOffsetPosition](A3D_GetOffsetPosition-es), coloca un objeto sobre otro sin acoplarlo.

## Ejemplo

Apila una caja sobre otra, girada un cuarto de vuelta, esté como esté girada la caja de abajo.

```pawn
stock StackCrate(Float:x, Float:y, Float:z, Float:rx, Float:ry, Float:rz) {
    new
        Float:topX,
        Float:topY,
        Float:topZ,
        Float:topRX,
        Float:topRY,
        Float:topRZ
    ;

    A3D_GetOffsetPosition(x, y, z, rx, ry, rz, 0.0, 0.0, 0.7, topX, topY, topZ);
    A3D_GetOffsetRotation(rx, ry, rz, 0.0, 0.0, 90.0, topRX, topRY, topRZ);

    return CreateObject(1271, topX, topY, topZ, topRX, topRY, topRZ);
}
```

## Relacionado

- [A3D_GetOffsetPosition](A3D_GetOffsetPosition-es): Encuentra dónde queda en el mundo un punto dado respecto a un objeto, como un lugar sobre una mesa o el final de una rampa.
- [A3D_GetLookRotation](A3D_GetLookRotation-es): Encuentra la rotación que gira el frente de un objeto, su eje Y, hacia un punto, como una cámara o una torreta.
