[English](A3D_FindNearestByRoute) | [Español](A3D_FindNearestByRoute-es) | **Português** | [Русский](A3D_FindNearestByRoute-ru)

Acha qual de vários pontos a melhor rota a partir de um ponto alcança primeiro, como o hospital mais perto pela estrada, e não em linha reta.

Todos os pontos são pesados numa só busca, que leva mais ou menos o tempo de algumas rotas.

```pawn
native A3D_FindNearestByRoute(
    Float:x,
    Float:y,
    Float:z,
    const Float:targetX[],
    const Float:targetY[],
    const Float:targetZ[],
    count = sizeof (targetX),
    A3D_ROUTE:type = A3D_ROUTE_FASTEST,
    Float:heading = -1.0,
    Float:reach = 300.0
);
```

## Parâmetros

| Parâmetro | Descrição | Padrão |
| --- | --- | --- |
| `Float:x` | Início no eixo X. |  |
| `Float:y` | Início no eixo Y. |  |
| `Float:z` | Início no eixo Z. |  |
| `const Float:targetX[]` | Pontos no eixo X. |  |
| `const Float:targetY[]` | Pontos no eixo Y. |  |
| `const Float:targetZ[]` | Pontos no eixo Z. |  |
| `count` | Quantidade de pontos. | `sizeof (targetX)` |
| `A3D_ROUTE:type` | Como as rotas pesam os caminhos. | `A3D_ROUTE_FASTEST` |
| `Float:heading` | Direção para onde o veículo aponta no início, ou `-1.0` para nenhuma. | `-1.0` |
| `Float:reach` | A que distância de cada ponto procurar um caminho, em metros. | `300.0` |

## Retorno

- O índice do ponto alcançado primeiro.
- `-1` quando nenhum pode ser alcançado.

## Observações

O lugar mais perto em linha reta muitas vezes não é o mais perto pela estrada. Do outro lado de um rio, de uma rodovia ou de um morro, a estrada pode dar uma volta enorme. Uma só busca pesa todos os lugares de uma vez, em mais ou menos o tempo de algumas rotas, muito menos que medir cada lugar.

Cada lugar vai para a estrada mais próxima dentro de `reach`. Um lugar sem estrada ao alcance fica de fora.

## Exemplo

Acha o hospital mais perto de um ponto pela estrada.

```pawn
static const Float:gHospitals[][3] = {
    { 1172.0, -1323.0, 15.4 },
    { 2034.0, -1405.0, 17.2 },
    { -2655.0, 639.0, 14.5 },
    { 1607.0, 1818.0, 10.8 }
};

stock NearestHospital(Float:x, Float:y, Float:z) {
    new
        Float:hospitalX[sizeof (gHospitals)],
        Float:hospitalY[sizeof (gHospitals)],
        Float:hospitalZ[sizeof (gHospitals)]
    ;

    for (new index; index != sizeof (gHospitals); ++index) {
        hospitalX[index] = gHospitals[index][0];
        hospitalY[index] = gHospitals[index][1];
        hospitalZ[index] = gHospitals[index][2];
    }

    return A3D_FindNearestByRoute(x, y, z, hospitalX, hospitalY, hospitalZ);
}
```

## Relacionadas

- [A3D_MeasureRoute](A3D_MeasureRoute-pt-BR): Mede a melhor rota entre dois pontos sem guardar ela, o que é mais rápido que encontrá-la.
- [A3D_FindRoute](A3D_FindRoute-pt-BR): Acha a melhor rota entre dois pontos pelos caminhos do jogo.
