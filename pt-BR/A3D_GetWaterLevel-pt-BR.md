[English](A3D_GetWaterLevel) | [Español](A3D_GetWaterLevel-es) | **Português** | [Русский](A3D_GetWaterLevel-ru)

Acha a altura da água num ponto do mapa.

Onde duas águas cobrem o ponto, conta a mais alta. Além das bordas do mapa fica o mar em `0.0`, como no jogo. O nível é o da água parada, sem ondas.

```pawn
native bool:A3D_GetWaterLevel(Float:x, Float:y, &Float:level);
```

## Parâmetros

| Parâmetro | Descrição |
| --- | --- |
| `Float:x` | Ponto no eixo X. |
| `Float:y` | Ponto no eixo Y. |
| `&Float:level` | Altura da superfície da água. |

## Retorno

- `true` quando a água cobre o ponto.
- `false` quando nenhuma água cobre ou o banco de dados não tem água.

## Observações

A água são os 307 polígonos do `water.dat` no [banco de dados do mapa](Map-Database-pt-BR). O nível ignora o que está em cima do ponto, então um ponto embaixo de um teto ou dentro de um prédio perto de uma piscina ainda recebe o nível da piscina. A [A3D_IsPointInWater](A3D_IsPointInWater-pt-BR) confere se o ponto está mesmo na água.

Uma chamada custa cerca de 0,2 microssegundo.

## Exemplo

Coloca um barco na água onde um jogador está, num píer.

```pawn
stock SpawnBoatHere(playerid) {
    new
        Float:x,
        Float:y,
        Float:z,
        Float:level
    ;

    GetPlayerPos(playerid, x, y, z);

    if (!A3D_GetWaterLevel(x, y, level)) {
        return INVALID_VEHICLE_ID;
    }

    return CreateVehicle(473, x, y, level + 0.5, 0.0, -1, -1, 60);
}
```

## Relacionadas

- [A3D_IsPointInWater](A3D_IsPointInWater-pt-BR): Se um ponto está na água do mapa.
- [A3D_SetBuoyancy](A3D_SetBuoyancy-pt-BR): Faz um objeto com física móvel boiar na água do mapa.
