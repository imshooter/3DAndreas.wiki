[English](A3D_EulerToQuaternion) | [Español](A3D_EulerToQuaternion-es) | **Português** | [Русский](A3D_EulerToQuaternion-ru)

Transforma a rotação de um objeto num quatérnio, na ordem do `GetVehicleRotationQuat`.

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

## Parâmetros

| Parâmetro | Descrição |
| --- | --- |
| `Float:rx` | Rotação no eixo X. |
| `Float:ry` | Rotação no eixo Y. |
| `Float:rz` | Rotação no eixo Z. |
| `&Float:w` | Parte real do quatérnio. |
| `&Float:x` | Parte do eixo X. |
| `&Float:y` | Parte do eixo Y. |
| `&Float:z` | Parte do eixo Z. |

## Retorno

- `true` quando o quatérnio foi escrito.

## Observações

Os ângulos são os do `SetObjectRot`. O quatérnio é o que o `GetVehicleRotationQuat` daria para um veículo girado do mesmo jeito, na mesma ordem: primeiro `w`, depois `x`, `y` e `z`. O ColAndreas escreve o `w` por último, então troque a ordem ao portar código.

## Exemplo

Diz se um veículo está girado como um objeto, contando as rampas.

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

## Relacionadas

- [A3D_QuaternionToEuler](A3D_QuaternionToEuler-pt-BR): Transforma um quatérnio, como um do `GetVehicleRotationQuat`, na rotação de um objeto.
- [A3D_GetRotation](A3D_GetRotation-pt-BR): A rotação de um objeto com física, como rotação de objeto.
