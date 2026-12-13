[English](A3D_GetNearestPathPoint) | [Español](A3D_GetNearestPathPoint-es) | **Português** | [Русский](A3D_GetNearestPathPoint-ru)

Acha o ponto mais próximo de um caminho que uma rota pode usar, e a direção do caminho nesse ponto.

Numa rua de mão única, o ângulo aponta no sentido do trânsito, o que coloca um veículo na estrada virado para o lado certo.

```pawn
native bool:A3D_GetNearestPathPoint(
    Float:x,
    Float:y,
    Float:z,
    &Float:pathX,
    &Float:pathY,
    &Float:pathZ,
    &Float:angle = 0.0,
    A3D_ROUTE:type = A3D_ROUTE_FASTEST,
    Float:reach = 100.0
);
```

## Parâmetros

| Parâmetro | Descrição | Padrão |
| --- | --- | --- |
| `Float:x` | Ponto no eixo X. |  |
| `Float:y` | Ponto no eixo Y. |  |
| `Float:z` | Ponto no eixo Z. |  |
| `&Float:pathX` | Ponto do caminho no eixo X. |  |
| `&Float:pathY` | Ponto do caminho no eixo Y. |  |
| `&Float:pathZ` | Ponto do caminho no eixo Z. |  |
| `&Float:angle` | Direção do caminho, como o `SetVehicleZAngle` recebe. | `0.0` |
| `A3D_ROUTE:type` | Quais caminhos contam. | `A3D_ROUTE_FASTEST` |
| `Float:reach` | Até que distância procurar, em metros. | `100.0` |

## Retorno

- `true` quando há um caminho ao alcance.
- `false` quando não há.

## Observações

O ponto fica na linha do caminho, que passa pelo meio da estrada. Numa rua de mão única, `angle` aponta no sentido do trânsito, e numa rua de mão dupla aponta para um dos dois sentidos. A `A3D_ROUTE_TRAFFIC` só acha as estradas por onde o trânsito do jogo anda, o que mantém um veículo criado longe de becos e estacionamentos.

## Exemplo

Coloca um veículo na estrada mais próxima, no sentido do trânsito.

```pawn
stock SpawnOnRoad(modelid, Float:x, Float:y, Float:z) {
    new
        Float:roadX,
        Float:roadY,
        Float:roadZ,
        Float:angle
    ;

    if (!A3D_GetNearestPathPoint(x, y, z, roadX, roadY, roadZ, angle, A3D_ROUTE_TRAFFIC)) {
        return INVALID_VEHICLE_ID;
    }

    return CreateVehicle(modelid, roadX, roadY, roadZ + 1.0, angle, -1, -1, 600);
}
```

## Relacionadas

- [A3D_FindRoute](A3D_FindRoute-pt-BR): Acha a melhor rota entre dois pontos pelos caminhos do jogo.
- [A3D_GetNearestWalkPoint](A3D_GetNearestWalkPoint-pt-BR): Acha o ponto mais próximo da malha de navegação, onde um pedestre pode ficar em pé.
