[English](A3D_IsPointOnScreen) | [Español](A3D_IsPointOnScreen-es) | **Português** | [Русский](A3D_IsPointOnScreen-ru)

Se um ponto aparece na tela de um jogador.

```pawn
native bool:A3D_IsPointOnScreen(playerid, Float:x, Float:y, Float:z, bool:sight = false);
```

## Parâmetros

| Parâmetro | Descrição | Padrão |
| --- | --- | --- |
| `playerid` | Jogador dono da tela. |  |
| `Float:x` | Ponto no eixo X. |  |
| `Float:y` | Ponto no eixo Y. |  |
| `Float:z` | Ponto no eixo Z. |  |
| `bool:sight` | Se a câmera precisa enxergar ele, com o mapa e os objetos estáticos no meio. | `false` |

## Retorno

- `true` quando o ponto aparece.
- `false` quando não aparece ou o jogador ainda não enviou uma câmera.

## Observações

O ponto aparece quando fica na frente da câmera e dentro das 640 por 448 unidades da tela. Com `sight`, a linha da câmera até o ponto também precisa estar livre do mapa e dos objetos estáticos, no mundo virtual do jogador.

## Exemplo

Recompensa um jogador que avista um pacote escondido.

```pawn
stock CheckPackage(playerid, Float:x, Float:y, Float:z) {
    if (GetPlayerDistanceFromPoint(playerid, x, y, z) > 30.0) {
        return;
    }

    if (!A3D_IsPointOnScreen(playerid, x, y, z, true)) {
        return;
    }

    SendClientMessage(playerid, -1, "You spotted a package.");
}
```

## Relacionadas

- [A3D_WorldToScreen](A3D_WorldToScreen-pt-BR): Acha onde um ponto do mundo aparece na tela de um jogador.
- [A3D_IsLineOfSight](A3D_IsLineOfSight-pt-BR): Se não há nada entre dois pontos.
