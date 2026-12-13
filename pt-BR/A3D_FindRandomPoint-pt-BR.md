[English](A3D_FindRandomPoint) | [Español](A3D_FindRandomPoint-es) | **Português** | [Русский](A3D_FindRandomPoint-ru)

Acha um lugar aleatório no chão em volta de um ponto onde algo cabe, como um spawn ou um item largado.

O lugar fica num chão virado para cima com até 45 graus de inclinação, fora da água, com espaço para uma esfera de `clearance` apoiada nele, livre do mapa e de qualquer tipo de corpo.

```pawn
native bool:A3D_FindRandomPoint(
    Float:x,
    Float:y,
    Float:z,
    Float:radius,
    &Float:spotX,
    &Float:spotY,
    &Float:spotZ,
    Float:height = 5.0,
    Float:clearance = 0.5,
    worldid = -1,
    interiorid = -1
);
```

## Parâmetros

| Parâmetro | Descrição | Padrão |
| --- | --- | --- |
| `Float:x` | Centro no eixo X. |  |
| `Float:y` | Centro no eixo Y. |  |
| `Float:z` | Centro no eixo Z. |  |
| `Float:radius` | Distância do centro dentro da qual procurar. |  |
| `&Float:spotX` | Lugar encontrado no eixo X. |  |
| `&Float:spotY` | Lugar encontrado no eixo Y. |  |
| `&Float:spotZ` | Altura do chão no lugar. |  |
| `Float:height` | Quanto acima e abaixo de `z` o chão é procurado. Dentro de um prédio, precisa ficar abaixo do teto. | `5.0` |
| `Float:clearance` | Raio do espaço necessário. | `0.5` |
| `worldid` | Mundo virtual onde procurar, ou `-1` para todos os mundos. | `-1` |
| `interiorid` | Interior a que se aplica, ou `-1` para todos os interiores. | `-1` |

## Retorno

- `true` quando um lugar foi encontrado.
- `false` quando nenhuma das 16 tentativas achou um.

## Como funciona

A native faz até 16 tentativas. Cada uma escolhe uma coluna ao acaso dentro do círculo, espalhadas por igual pela área dele, e desce por ela de `z + height` até `z - height` procurando o mapa e os objetos estáticos. A coluna é aceita quando:

1. o chão está virado para cima com até 45 graus em relação à vertical;
2. o chão fica fora da água;
3. uma esfera de `clearance` apoiada no chão não toca nada, nem o mapa nem nenhum tipo de corpo.

O ponto escrito fica no chão. Some a altura do que vai ser colocado ali, cerca de um metro para um jogador.

Dentro de um prédio, mantenha `z + height` abaixo do teto, ou as colunas acham o telhado. Os lugares mudam de uma chamada para outra. Quando as 16 tentativas falham, como numa sala cheia ou num morro íngreme, a native retorna `false`.

## Exemplo

Espalha o saque de uma caixa em volta dela.

```pawn
stock ScatterLoot(Float:x, Float:y, Float:z, count) {
    new
        Float:spotX,
        Float:spotY,
        Float:spotZ
    ;

    for (new i; i != count; ++i) {
        if (!A3D_FindRandomPoint(x, y, z, 4.0, spotX, spotY, spotZ, 3.0, 0.3)) {
            continue;
        }

        CreatePickup(1212, 1, spotX, spotY, spotZ + 0.5);
    }
}
```

## Relacionadas

- [A3D_FindGround](A3D_FindGround-pt-BR): Acha o chão embaixo de um ponto.
- [A3D_IsModelColliding](A3D_IsModelColliding-pt-BR): Se um modelo tocaria em algo numa posição.
- [A3D_IsPointInsideMap](A3D_IsPointInsideMap-pt-BR): Se um ponto está dentro da colisão do mapa, como um jogador que caiu embaixo do chão ou dentro de um modelo fechado.
