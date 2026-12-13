[English](A3D_QuaternionToEuler) | **Español** | [Português](A3D_QuaternionToEuler-pt-BR) | [Русский](A3D_QuaternionToEuler-ru)

Convierte un cuaternión, como uno de `GetVehicleRotationQuat`, en la rotación de un objeto.

```pawn
native bool:A3D_QuaternionToEuler(
    Float:w,
    Float:x,
    Float:y,
    Float:z,
    &Float:rx,
    &Float:ry,
    &Float:rz
);
```

## Parámetros

| Parámetro | Descripción |
| --- | --- |
| `Float:w` | Parte real del cuaternión. |
| `Float:x` | Parte del eje X. |
| `Float:y` | Parte del eje Y. |
| `Float:z` | Parte del eje Z. |
| `&Float:rx` | Rotación en el eje X. |
| `&Float:ry` | Rotación en el eje Y. |
| `&Float:rz` | Rotación en el eje Z. |

## Devuelve

- `true` si se escribió la rotación.

## Observaciones

Lo inverso de [A3D_EulerToQuaternion](A3D_EulerToQuaternion-es). Convierte la rotación de un vehículo en la rotación de un objeto, en todos los ejes, mientras que el ángulo de orientación de un vehículo solo da el rumbo.

## Ejemplo

Deja un vehículo destrozado girado exactamente como estaba el vehículo, también en una pendiente.

```pawn
stock LeaveWreck(vehicleid) {
    new
        Float:x,
        Float:y,
        Float:z,
        Float:w,
        Float:qx,
        Float:qy,
        Float:qz,
        Float:rx,
        Float:ry,
        Float:rz
    ;

    GetVehiclePos(vehicleid, x, y, z);
    GetVehicleRotationQuat(vehicleid, w, qx, qy, qz);
    A3D_QuaternionToEuler(w, qx, qy, qz, rx, ry, rz);

    return CreateObject(3593, x, y, z, rx, ry, rz);
}
```

## Relacionado

- [A3D_EulerToQuaternion](A3D_EulerToQuaternion-es): Convierte la rotación de un objeto en un cuaternión, en el orden de `GetVehicleRotationQuat`.
- [A3D_GetVehicleOffsetPosition](A3D_GetVehicleOffsetPosition-es): Encuentra dónde queda en el mundo un punto dado respecto a un vehículo, tal como está colocado e inclinado ahora.
