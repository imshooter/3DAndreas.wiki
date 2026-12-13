[English](A3D_EulerToQuaternion) | **Español** | [Português](A3D_EulerToQuaternion-pt-BR) | [Русский](A3D_EulerToQuaternion-ru)

Convierte la rotación de un objeto en un cuaternión, en el orden de `GetVehicleRotationQuat`.

```pawn
native bool:A3D_EulerToQuaternion(
    Float:rx,
    Float:ry,
    Float:rz,
    &Float:w,
    &Float:x,
    &Float:y,
    &Float:z
);
```

## Parámetros

| Parámetro | Descripción |
| --- | --- |
| `Float:rx` | Rotación en el eje X. |
| `Float:ry` | Rotación en el eje Y. |
| `Float:rz` | Rotación en el eje Z. |
| `&Float:w` | Parte real del cuaternión. |
| `&Float:x` | Parte del eje X. |
| `&Float:y` | Parte del eje Y. |
| `&Float:z` | Parte del eje Z. |

## Devuelve

- `true` si se escribió el cuaternión.

## Observaciones

Los ángulos son los de `SetObjectRot`. El cuaternión es el que daría `GetVehicleRotationQuat` para un vehículo girado de la misma forma, en el mismo orden: primero `w` y después `x`, `y` y `z`. ColAndreas escribe `w` al final, así que cambia el orden al portar código.

## Ejemplo

Dice si un vehículo está girado como un objeto, pendientes incluidas.

```pawn
stock bool:IsTurnedLike(vehicleid, Float:rx, Float:ry, Float:rz) {
    new
        Float:w,
        Float:x,
        Float:y,
        Float:z,
        Float:vehicleW,
        Float:vehicleX,
        Float:vehicleY,
        Float:vehicleZ
    ;

    A3D_EulerToQuaternion(rx, ry, rz, w, x, y, z);
    GetVehicleRotationQuat(vehicleid, vehicleW, vehicleX, vehicleY, vehicleZ);

    return floatabs(w * vehicleW + x * vehicleX + y * vehicleY + z * vehicleZ) > 0.99;
}
```

## Relacionado

- [A3D_QuaternionToEuler](A3D_QuaternionToEuler-es): Convierte un cuaternión, como uno de `GetVehicleRotationQuat`, en la rotación de un objeto.
- [A3D_GetRotation](A3D_GetRotation-es): La rotación de un objeto con física, como rotación de objeto.
