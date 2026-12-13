[English](A3D_IsPointInWater) | [Español](A3D_IsPointInWater-es) | **Português** | [Русский](A3D_IsPointInWater-ru)

Se um ponto está na água do mapa.

O ponto precisa estar abaixo da superfície, sem nada do mapa entre os dois, então a piscina de um interior colocado acima da cidade não alaga as ruas embaixo dela. A água não guarda em que interior está, então para esta checagem conta o mapa de todos os interiores.

```pawn
native bool:A3D_IsPointInWater(Float:x, Float:y, Float:z, &Float:depth = 0.0, worldid = -1);
```

## Parâmetros

| Parâmetro | Descrição | Padrão |
| --- | --- | --- |
| `Float:x` | Ponto no eixo X. |  |
| `Float:y` | Ponto no eixo Y. |  |
| `Float:z` | Ponto no eixo Z. |  |
| `&Float:depth` | Quanto abaixo da superfície o ponto está. | `0.0` |
| `worldid` | Mundo da geometria do mapa acima do ponto, ou `-1` para todos os mundos. | `-1` |

## Retorno

- `true` quando o ponto está na água.
- `false` quando não está ou o banco de dados não tem água.

## Observações

`depth` é a altura da superfície acima do ponto. Um jogador fica com água até a cintura quando a posição dele está a uns `0.0` de profundidade, e fica embaixo da água quando passa de `1.0`.

Uma chamada custa cerca de 0,6 microssegundo, com o raio incluído.

## Exemplo

Diz se um jogador está mergulhando.

```pawn
stock bool:IsDiving(playerid) {
    new
        Float:x,
        Float:y,
        Float:z,
        Float:depth
    ;

    GetPlayerPos(playerid, x, y, z);

    if (!A3D_IsPointInWater(x, y, z, depth)) {
        return false;
    }

    return depth > 1.0;
}
```

## Relacionadas

- [A3D_GetWaterLevel](A3D_GetWaterLevel-pt-BR): Acha a altura da água num ponto do mapa.
- [A3D_SetBuoyancy](A3D_SetBuoyancy-pt-BR): Faz um objeto com física móvel boiar na água do mapa.
- [A3D_RayCast](A3D_RayCast-pt-BR): Acha a primeira coisa que um segmento entre dois pontos acerta.
