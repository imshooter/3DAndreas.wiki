[English](A3D_SetPlanar) | [Español](A3D_SetPlanar-es) | **Português** | [Русский](A3D_SetPlanar-ru)

Mantém um objeto com física móvel na altura dele, para que só se mova pelo chão.

```pawn
native bool:A3D_SetPlanar(Physic:physicid, bool:planar = true);
```

## Parâmetros

| Parâmetro | Descrição | Padrão |
| --- | --- | --- |
| `Physic:physicid` | Objeto com física a mudar. |  |
| `bool:planar` | `true` para manter a altura, `false` para deixar ele se mover livre de novo. | `true` |

## Retorno

- `true` quando foi mudado.
- `false` quando `physicid` não é um objeto com física móvel.

## Observações

Um objeto plano nunca sobe nem desce. A gravidade e todo empurrão ao longo do eixo Z são ignorados enquanto ele é plano, então ele desliza e rola no plano em que estava. Ele continua girando livre.

Mantém na mesa as bolas que nunca podem pular, ou os objetos de um jogo num piso plano.

## Exemplo

Um bloco para um jogo de mesa que desliza no gelo.

```pawn
stock Physic:CreateSlidingBlock(modelid, Float:x, Float:y, Float:z) {
    new const
        Physic:block = A3D_CreateBox(modelid, 0.1, 0.1, 0.04, x, y, z, 0.0, 0.0, 0.0, 0.2)
    ;

    A3D_SetPlanar(block);
    A3D_SetFriction(block, 0.05);

    return block;
}
```

## Relacionadas

- [A3D_SetRollingFriction](A3D_SetRollingFriction-pt-BR): Freia um objeto com física móvel numa quantidade constante, como uma bola rolando no pano.
- [A3D_SetGravity](A3D_SetGravity-pt-BR): Define com que força um objeto com física móvel cai.
