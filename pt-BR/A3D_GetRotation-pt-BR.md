[English](A3D_GetRotation) | [Español](A3D_GetRotation-es) | **Português** | [Русский](A3D_GetRotation-ru)

A rotação de um objeto com física, como rotação de objeto.

```pawn
native bool:A3D_GetRotation(Physic:physicid, &Float:rx, &Float:ry, &Float:rz);
```

## Parâmetros

| Parâmetro | Descrição |
| --- | --- |
| `Physic:physicid` | Objeto com física a ler. |
| `&Float:rx` | Rotação no eixo X. |
| `&Float:ry` | Rotação no eixo Y. |
| `&Float:rz` | Rotação no eixo Z. |

## Retorno

- `true` quando a rotação foi escrita.
- `false` quando `physicid` não é um objeto com física.

## Observações

Os ângulos podem ser diferentes dos passados para a [A3D_SetRotation](A3D_SetRotation-pt-BR) e ainda descrever a mesma rotação, porque vários conjuntos de ângulos giram um objeto do mesmo jeito.

## Exemplo

Diz se um caixote caiu de lado.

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

## Relacionadas

- [A3D_SetRotation](A3D_SetRotation-pt-BR): Gira um objeto com física para uma rotação nova na hora.
- [A3D_EulerToQuaternion](A3D_EulerToQuaternion-pt-BR): Transforma a rotação de um objeto num quatérnio, na ordem do `GetVehicleRotationQuat`.
