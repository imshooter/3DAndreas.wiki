[English](A3D_GetRotation) | **Español** | [Português](A3D_GetRotation-pt-BR) | [Русский](A3D_GetRotation-ru)

La rotación de un objeto con física, como rotación de objeto.

```pawn
native bool:A3D_GetRotation(Physic:physicid, &Float:rx, &Float:ry, &Float:rz);
```

## Parámetros

| Parámetro | Descripción |
| --- | --- |
| `Physic:physicid` | Objeto con física que se lee. |
| `&Float:rx` | Rotación en el eje X. |
| `&Float:ry` | Rotación en el eje Y. |
| `&Float:rz` | Rotación en el eje Z. |

## Devuelve

- `true` si se escribió la rotación.
- `false` si `physicid` no es un objeto con física.

## Observaciones

Los ángulos pueden ser distintos de los que se pasaron a [A3D_SetRotation](A3D_SetRotation-es) y aun así describir la misma rotación, porque varios conjuntos de ángulos giran un objeto de la misma forma.

## Ejemplo

Dice si una caja cayó de lado.

```pawn
stock bool:HasTippedOver(Physic:crate) {
    new
        Float:rx,
        Float:ry,
        Float:rz
    ;

    if (!A3D_GetRotation(crate, rx, ry, rz)) {
        return false;
    }

    return floatcos(rx, degrees) * floatcos(ry, degrees) < 0.5;
}
```

## Relacionado

- [A3D_SetRotation](A3D_SetRotation-es): Gira un objeto con física a una rotación nueva al instante.
- [A3D_EulerToQuaternion](A3D_EulerToQuaternion-es): Convierte la rotación de un objeto en un cuaternión, en el orden de `GetVehicleRotationQuat`.
