[English](A3D_QuaternionToEuler) | [Español](A3D_QuaternionToEuler-es) | **Português** | [Русский](A3D_QuaternionToEuler-ru)

Transforma um quatérnio, como um do `GetVehicleRotationQuat`, na rotação de um objeto.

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

## Parâmetros

| Parâmetro | Descrição |
| --- | --- |
| `Float:w` | Parte real do quatérnio. |
| `Float:x` | Parte do eixo X. |
| `Float:y` | Parte do eixo Y. |
| `Float:z` | Parte do eixo Z. |
| `&Float:rx` | Rotação no eixo X. |
| `&Float:ry` | Rotação no eixo Y. |
| `&Float:rz` | Rotação no eixo Z. |

## Retorno

- `true` quando a rotação foi escrita.

## Observações

O inverso da [A3D_EulerToQuaternion](A3D_EulerToQuaternion-pt-BR). Ela transforma a rotação de um veículo na rotação de um objeto, em todos os eixos, enquanto o ângulo de orientação de um veículo só dá a direção.

## Exemplo

Deixa uma carcaça girada exatamente como o veículo estava, numa rampa também.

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

## Relacionadas

- [A3D_EulerToQuaternion](A3D_EulerToQuaternion-pt-BR): Transforma a rotação de um objeto num quatérnio, na ordem do `GetVehicleRotationQuat`.
- [A3D_GetVehicleOffsetPosition](A3D_GetVehicleOffsetPosition-pt-BR): Acha onde fica no mundo um ponto dado em relação a um veículo, do jeito que ele está e está inclinado agora.
