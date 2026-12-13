[English](A3D_GetPlayerTarget) | [Español](A3D_GetPlayerTarget-es) | **Português** | [Русский](A3D_GetPlayerTarget-ru)

Acha para o que um jogador está olhando, pela câmera dele.

Lê a última câmera que o cliente enviou. O jogador e o veículo em que ele está nunca são acertados.

```pawn
native bool:A3D_GetPlayerTarget(
    playerid,
    &Float:x,
    &Float:y,
    &Float:z,
    &A3D_HIT:type = A3D_HIT_MAP,
    &hitid = 0,
    &material = 0,
    Float:range = 100.0,
    A3D_COLLIDE:flags = A3D_COLLIDE_ALL
);
```

## Parâmetros

| Parâmetro | Descrição | Padrão |
| --- | --- | --- |
| `playerid` | Jogador que olha. |  |
| `&Float:x` | Ponto olhado no eixo X. |  |
| `&Float:y` | Ponto olhado no eixo Y. |  |
| `&Float:z` | Ponto olhado no eixo Z. |  |
| `&A3D_HIT:type` | O que está sendo olhado. | `A3D_HIT_MAP` |
| `&hitid` | Modelo do objeto do mapa, ou o objeto com física, objeto estático, jogador, veículo ou ator olhado. | `0` |
| `&material` | Superfície do jogo olhada, veja a `A3D_GetMaterialName`. | `0` |
| `Float:range` | Até que distância olhar. | `100.0` |
| `A3D_COLLIDE:flags` | O que pode ser olhado. | `A3D_COLLIDE_ALL` |

## Retorno

- `true` quando algo está sendo olhado dentro de `range`.
- `false` quando nada está, ou o jogador não está conectado ou ainda não enviou uma câmera.

## Observações

O raio sai da câmera do jogador e segue a direção dela, como o cliente enviou por último. O jogador e o veículo em que ele está nunca são acertados, então uma câmera atrás do jogador olha além dele.

O cliente envia a câmera enquanto está a pé. Bots do componente de NPCs não enviam nenhuma, e um jogador que acabou de dar spawn pode ainda não ter enviado. Nos dois casos, o retorno é `false`. [A tela](Screen-pt-BR) explica de onde vêm os dados da câmera.

## Exemplo

Empurra o objeto com física para o qual o jogador está olhando, quando ele está perto.

```pawn
public OnPlayerKeyStateChange(playerid, KEY:newkeys, KEY:oldkeys) {
    if (!(newkeys & KEY_YES)) {
        return 1;
    }

    new
        Float:x,
        Float:y,
        Float:z,
        A3D_HIT:type,
        hitid,
        material
    ;

    if (!A3D_GetPlayerTarget(playerid, x, y, z, type, hitid, material, 4.0)) {
        return 1;
    }

    if (type != A3D_HIT_OBJECT) {
        return 1;
    }

    A3D_ApplyImpulse(Physic:hitid, 0.0, 0.0, 30.0);

    return 1;
}
```

## Relacionadas

- [A3D_GetScreenTarget](A3D_GetScreenTarget-pt-BR): Acha o que um ponto da tela de um jogador mostra, como o lugar onde ele clicou numa grade de text draws.
- [A3D_RayCast](A3D_RayCast-pt-BR): Acha a primeira coisa que um segmento entre dois pontos acerta.
- [A3D_WorldToScreen](A3D_WorldToScreen-pt-BR): Acha onde um ponto do mundo aparece na tela de um jogador.
