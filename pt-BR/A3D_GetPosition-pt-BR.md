[English](A3D_GetPosition) | [Español](A3D_GetPosition-es) | **Português** | [Русский](A3D_GetPosition-ru)

A posição de um objeto com física.

```pawn
native bool:A3D_GetPosition(Physic:physicid, &Float:x, &Float:y, &Float:z);
```

## Parâmetros

| Parâmetro | Descrição |
| --- | --- |
| `Physic:physicid` | Objeto com física a ler. |
| `&Float:x` | Posição no eixo X. |
| `&Float:y` | Posição no eixo Y. |
| `&Float:z` | Posição no eixo Z. |

## Retorno

- `true` quando a posição foi escrita.
- `false` quando `physicid` não é um objeto com física.

## Observações

A posição de uma esfera ou de uma caixa é o centro dela. A posição de um objeto em forma de modelo é a origem do modelo, o mesmo lugar onde um objeto desse modelo seria criado.

## Exemplo

```pawn
stock Float:GetObjectDistance(playerid, Physic:physicid) {
    new
        Float:x,
        Float:y,
        Float:z
    ;

    if (!A3D_GetPosition(physicid, x, y, z)) {
        return -1.0;
    }

    return GetPlayerDistanceFromPoint(playerid, x, y, z);
}
```

## Relacionadas

- [A3D_SetPosition](A3D_SetPosition-pt-BR): Leva um objeto com física para um lugar novo na hora.
- [A3D_GetRotation](A3D_GetRotation-pt-BR): A rotação de um objeto com física, como rotação de objeto.
- [A3D_GetVelocity](A3D_GetVelocity-pt-BR): A velocidade de um objeto com física móvel.
