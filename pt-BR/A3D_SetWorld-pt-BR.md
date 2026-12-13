[English](A3D_SetWorld) | [Español](A3D_SetWorld-es) | **Português** | [Русский](A3D_SetWorld-ru)

Leva um objeto com física, um objeto estático ou uma zona para outro mundo virtual.

```pawn
native bool:A3D_SetWorld(Physic:physicid, worldid);
```

## Parâmetros

| Parâmetro | Descrição |
| --- | --- |
| `Physic:physicid` | Objeto com física a mover. |
| `worldid` | Mundo virtual, ou `-1` para todos os mundos. |

## Retorno

- `true` quando ele foi movido.
- `false` quando `physicid` não é um objeto com física.

## Observações

Um objeto de um mundo colide com os corpos desse mundo e com os de todos os mundos, `-1`. O mapa pertence a todos os mundos, menos aqueles em que um objeto do mapa foi removido com a [A3D_RemoveBuilding](A3D_RemoveBuilding-pt-BR). As consultas enxergam um objeto quando procuram no mundo dele ou em todos os mundos.

O mundo só decide as colisões. O objeto global que o componente cria aparece em todos os mundos. Para mostrar um objeto num mundo só, dê a ele um objeto do streamer desse mundo com a [A3D_AttachDynamicObject](A3D_AttachDynamicObject-pt-BR).

Um objeto móvel acorda quando o mundo dele muda.

## Exemplo

```pawn
stock MoveBallToPlayerWorld(Physic:ball, playerid) {
    A3D_SetWorld(ball, GetPlayerVirtualWorld(playerid));
}
```

## Relacionadas

- [A3D_GetWorld](A3D_GetWorld-pt-BR): O mundo virtual de um objeto com física.
- [A3D_SetInterior](A3D_SetInterior-pt-BR): Leva um objeto com física, um objeto estático ou uma zona para outro interior. Um objeto do streamer que o mostra mantém o próprio interior.
- [A3D_AttachDynamicObject](A3D_AttachDynamicObject-pt-BR): Mostra um objeto com física móvel com um objeto do streamer em vez de um objeto global.
- [A3D_CreateObject](A3D_CreateObject-pt-BR): Cria um objeto com física móvel com a forma da colisão de um modelo, ou como o `models.json` descreve o modelo.
