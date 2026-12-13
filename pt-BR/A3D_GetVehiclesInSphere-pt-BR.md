[English](A3D_GetVehiclesInSphere) | [Español](A3D_GetVehiclesInSphere-es) | **Português** | [Русский](A3D_GetVehiclesInSphere-ru)

Acha os veículos a uma certa distância de um ponto, do mais perto para o mais longe.

```pawn
native A3D_GetVehiclesInSphere(
    Float:x,
    Float:y,
    Float:z,
    Float:radius,
    vehicles[],
    size = sizeof (vehicles),
    worldid = -1,
    interiorid = -1,
    bool:sight = false
);
```

## Parâmetros

| Parâmetro | Descrição | Padrão |
| --- | --- | --- |
| `Float:x` | Centro no eixo X. |  |
| `Float:y` | Centro no eixo Y. |  |
| `Float:z` | Centro no eixo Z. |  |
| `Float:radius` | Distância do centro. |  |
| `vehicles[]` | Os veículos encontrados. |  |
| `size` | Espaço em `vehicles`. | `sizeof (vehicles)` |
| `worldid` | Mundo virtual dos veículos, ou `-1` para qualquer um. | `-1` |
| `interiorid` | Interior dos veículos, ou `-1` para qualquer um. | `-1` |
| `bool:sight` | Se o centro precisa enxergar eles, com o mapa e os objetos estáticos no meio. | `false` |

## Retorno

- A quantidade de veículos escritos.

## Observações

Um veículo é medido a partir da posição dele, o centro do modelo. Com `sight`, a linha do centro até essa posição precisa estar livre do mapa e dos objetos estáticos. Os veículos são escritos do mais perto para o mais longe.

## Exemplo

Um mecânico conserta todos os veículos a menos de dez metros.

```pawn
stock RepairAround(playerid) {
    new
        Float:x,
        Float:y,
        Float:z,
        vehicles[32],
        count
    ;

    GetPlayerPos(playerid, x, y, z);
    count = A3D_GetVehiclesInSphere(
        x,
        y,
        z,

        10.0,
        vehicles,

        .worldid = GetPlayerVirtualWorld(playerid)
    );

    for (new i; i != count; ++i) {
        RepairVehicle(vehicles[i]);
    }
}
```

## Relacionadas

- [A3D_GetPlayersInSphere](A3D_GetPlayersInSphere-pt-BR): Acha os jogadores a uma certa distância de um ponto, do mais perto para o mais longe.
- [A3D_GetVehicleOffsetPosition](A3D_GetVehicleOffsetPosition-pt-BR): Acha onde fica no mundo um ponto dado em relação a um veículo, do jeito que ele está e está inclinado agora.
- [A3D_OverlapBox](A3D_OverlapBox-pt-BR): Acha tudo o que uma caixa sobrepõe, como o espaço que um veículo ou um objeto precisa.
