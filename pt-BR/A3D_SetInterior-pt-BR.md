[English](A3D_SetInterior) | [Español](A3D_SetInterior-es) | **Português** | [Русский](A3D_SetInterior-ru)

Leva um objeto com física, um objeto estático ou uma zona para outro interior. Um objeto do streamer que o mostra mantém o próprio interior.

```pawn
native bool:A3D_SetInterior(Physic:physicid, interiorid);
```

## Parâmetros

| Parâmetro | Descrição |
| --- | --- |
| `Physic:physicid` | Objeto com física a mover. |
| `interiorid` | Interior, ou `-1` para todos os interiores. |

## Retorno

- `true` quando ele foi movido.
- `false` quando `physicid` não é um objeto com física.

## Observações

Um objeto de um interior colide com os corpos desse interior e com os de todos os interiores, `-1`, no mesmo mundo. Cada peça do mapa mantém o interior que o jogo dá a ela, então uma caixa no interior 5 só cai nos pisos do interior 5. Atores e água não têm interior e encontram todos.

Duas casas montadas no mesmo interior em dois mundos nunca dividem corpos, e dois interiores no mesmo lugar de um mundo também não.

O interior só decide as colisões. Um objeto do streamer passado com a [A3D_AttachDynamicObject](A3D_AttachDynamicObject-pt-BR) mantém o próprio interior, então mude os dois.

Um objeto móvel acorda quando o interior dele muda.

## Exemplo

```pawn
stock MoveBallToPlayerInterior(Physic:ball, playerid) {
    A3D_SetWorld(ball, GetPlayerVirtualWorld(playerid));
    A3D_SetInterior(ball, GetPlayerInterior(playerid));
}
```

## Relacionadas

- [A3D_GetInterior](A3D_GetInterior-pt-BR): O interior de um objeto com física.
- [A3D_SetWorld](A3D_SetWorld-pt-BR): Leva um objeto com física, um objeto estático ou uma zona para outro mundo virtual.
- [A3D_AttachDynamicObject](A3D_AttachDynamicObject-pt-BR): Mostra um objeto com física móvel com um objeto do streamer em vez de um objeto global.
