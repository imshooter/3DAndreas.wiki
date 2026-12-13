[English](A3D_SetRotation) | [Español](A3D_SetRotation-es) | **Português** | [Русский](A3D_SetRotation-ru)

Gira um objeto com física para uma rotação nova na hora.

Objetos com física apoiados nele acordam e caem.

```pawn
native bool:A3D_SetRotation(Physic:physicid, Float:rx, Float:ry, Float:rz);
```

## Parâmetros

| Parâmetro | Descrição |
| --- | --- |
| `Physic:physicid` | Objeto com física a girar. |
| `Float:rx` | Rotação no eixo X. |
| `Float:ry` | Rotação no eixo Y. |
| `Float:rz` | Rotação no eixo Z. |

## Retorno

- `true` quando ele foi girado.
- `false` quando `physicid` não é um objeto com física.

## Observações

A rotação é a do `SetObjectRot`, em graus. O objeto gira na hora e os jogadores veem ele girado na hora. O giro continua e um objeto móvel acorda.

## Exemplo

Põe de pé de novo um caixote que caiu.

```pawn
stock StandUp(Physic:crate) {
    new
        Float:rx,
        Float:ry,
        Float:rz
    ;

    A3D_GetRotation(crate, rx, ry, rz);
    A3D_SetRotation(crate, 0.0, 0.0, rz);
}
```

## Relacionadas

- [A3D_GetRotation](A3D_GetRotation-pt-BR): A rotação de um objeto com física, como rotação de objeto.
- [A3D_SetPosition](A3D_SetPosition-pt-BR): Leva um objeto com física para um lugar novo na hora.
- [A3D_GetSurfaceRotation](A3D_GetSurfaceRotation-pt-BR): Acha a rotação que apoia um objeto numa superfície, como um caixote numa rampa.
