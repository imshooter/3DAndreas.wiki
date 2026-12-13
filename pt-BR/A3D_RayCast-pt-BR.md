[English](A3D_RayCast) | [Español](A3D_RayCast-es) | **Português** | [Русский](A3D_RayCast-ru)

Acha a primeira coisa que um segmento entre dois pontos acerta.

O mapa é acertado pelos dois lados das superfícies, porque a colisão do jogo tem um lado só. Zonas nunca são acertadas, jogadores só a pé, e um segmento que começa dentro de uma caixa, uma esfera, um jogador ou um veículo sai sem enxergar ele.

```pawn
native bool:A3D_RayCast(
    Float:startX,
    Float:startY,
    Float:startZ,
    Float:endX,
    Float:endY,
    Float:endZ,
    &Float:x,
    &Float:y,
    &Float:z,
    &A3D_HIT:type = A3D_HIT_MAP,
    &hitid = 0,
    &material = 0,
    worldid = -1,
    A3D_COLLIDE:flags = A3D_COLLIDE_ALL,
    interiorid = -1
);
```

## Parâmetros

| Parâmetro | Descrição | Padrão |
| --- | --- | --- |
| `Float:startX` | Início do segmento no eixo X. |  |
| `Float:startY` | Início no eixo Y. |  |
| `Float:startZ` | Início no eixo Z. |  |
| `Float:endX` | Fim do segmento no eixo X. |  |
| `Float:endY` | Fim no eixo Y. |  |
| `Float:endZ` | Fim no eixo Z. |  |
| `&Float:x` | Ponto acertado no eixo X. |  |
| `&Float:y` | Ponto acertado no eixo Y. |  |
| `&Float:z` | Ponto acertado no eixo Z. |  |
| `&A3D_HIT:type` | O que foi acertado. | `A3D_HIT_MAP` |
| `&hitid` | Modelo do objeto do mapa, ou o objeto com física, objeto estático, jogador, veículo ou ator acertado. | `0` |
| `&material` | Superfície do jogo acertada, veja a `A3D_GetMaterialName`. | `0` |
| `worldid` | Mundo virtual onde procurar, ou `-1` para todos os mundos. | `-1` |
| `A3D_COLLIDE:flags` | O que o segmento pode acertar. | `A3D_COLLIDE_ALL` |
| `interiorid` | Interior a que se aplica, ou `-1` para todos os interiores. | `-1` |

## Retorno

- `true` quando algo foi acertado.
- `false` quando o segmento está livre.

## Observações

O segmento é percorrido do início ao fim e o acerto mais perto é guardado. [Consultas ao mundo](World-Queries-pt-BR) cobre o que todas as consultas têm em comum. Resumindo:

- O mapa é acertado pelos dois lados das faces, então um raio lançado de dentro de um prédio bate nas paredes dele. Esferas, caixas, jogadores, veículos e atores só são acertados por fora, então um raio que começa dentro de um jogador sai sem enxergar ele.
- `hitid` é o modelo de um objeto do mapa, o id de um objeto com física ou de um objeto estático, ou o id do jogador, veículo ou ator acertado. Veja [Tipos de acerto](Hit-Types-pt-BR).
- `material` é a superfície do jogo acertada, de `0` a `178`. Veja [Superfícies](Surfaces-pt-BR).
- A água só para o raio quando `flags` tem `A3D_COLLIDE_WATER`. Um acerto na água dá `A3D_HIT_WATER`, com `0` como id e como superfície.
- Zonas nunca são acertadas, e jogadores só enquanto estão a pé. Um jogador num veículo está dentro da caixa dele.

Um raio de 100 metros custa cerca de 1,6 microssegundo. Veja [Desempenho](Performance-pt-BR).

## Exemplo

Diz para um jogador o que está na frente dele.

```pawn
public OnPlayerCommandText(playerid, cmdtext[]) {
    if (strcmp(cmdtext, "/ahead", true) == 0) {
        new
            Float:x,
            Float:y,
            Float:z,
            Float:angle,
            Float:hitX,
            Float:hitY,
            Float:hitZ,
            A3D_HIT:type,
            hitid,
            material
        ;

        GetPlayerPos(playerid, x, y, z);
        GetPlayerFacingAngle(playerid, angle);

        if (!A3D_RayCast(
            x,
            y,
            z + 0.5,

            x - 50.0 * floatsin(angle, degrees),
            y + 50.0 * floatcos(angle, degrees),
            z + 0.5,

            hitX,
            hitY,
            hitZ,

            type,
            hitid,
            material,
            GetPlayerVirtualWorld(playerid)
        )) {
            SendClientMessage(playerid, -1, "Nothing within 50 metres ahead.");

            return 1;
        }

        SendClientMessage(
            playerid,
            -1,
            "Something of type %i with id %i stands %.1f metres ahead.",
            _:type,
            hitid,
            GetPlayerDistanceFromPoint(playerid, hitX, hitY, hitZ)
        );

        return 1;
    }

    return 0;
}
```

## Relacionadas

- [A3D_RayCastNormal](A3D_RayCastNormal-pt-BR): Acha a primeira coisa que um segmento acerta e a direção para onde a superfície dela aponta nesse ponto.
- [A3D_RayCastAll](A3D_RayCastAll-pt-BR): Acha tudo o que um segmento acerta, do mais perto para o mais longe.
- [A3D_IsLineOfSight](A3D_IsLineOfSight-pt-BR): Se não há nada entre dois pontos.
- [A3D_FindGround](A3D_FindGround-pt-BR): Acha o chão embaixo de um ponto.
- [A3D_SweepSphere](A3D_SweepSphere-pt-BR): Move uma esfera ao longo de um segmento e acha onde ela encosta em algo primeiro.
