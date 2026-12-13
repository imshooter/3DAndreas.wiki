[English](A3D_IsModelColliding) | [Español](A3D_IsModelColliding-es) | **Português** | [Русский](A3D_IsModelColliding-ru)

Se um modelo tocaria em algo numa posição.

Para na primeira coisa que encontra, então é mais barata que a `A3D_OverlapModel`. O modelo conta como a forma com que ele se move, como na `A3D_OverlapModel`.

```pawn
native bool:A3D_IsModelColliding(
    modelid,
    Float:x,
    Float:y,
    Float:z,
    Float:rx = 0.0,
    Float:ry = 0.0,
    Float:rz = 0.0,
    worldid = -1,
    A3D_COLLIDE:flags = A3D_COLLIDE_ALL,
    interiorid = -1
);
```

## Parâmetros

| Parâmetro | Descrição | Padrão |
| --- | --- | --- |
| `modelid` | Modelo a colocar. |  |
| `Float:x` | Posição no eixo X. |  |
| `Float:y` | Posição no eixo Y. |  |
| `Float:z` | Posição no eixo Z. |  |
| `Float:rx` | Rotação no eixo X. | `0.0` |
| `Float:ry` | Rotação no eixo Y. | `0.0` |
| `Float:rz` | Rotação no eixo Z. | `0.0` |
| `worldid` | Mundo virtual onde procurar, ou `-1` para todos os mundos. | `-1` |
| `A3D_COLLIDE:flags` | O que pode ser tocado. | `A3D_COLLIDE_ALL` |
| `interiorid` | Interior a que se aplica, ou `-1` para todos os interiores. | `-1` |

## Retorno

- `true` quando ele tocaria em algo.
- `false` quando o lugar está livre, ou o modelo não tem colisão nem forma no `models.json`.

## Observações

O modelo conta como a envoltória convexa dele, como na [A3D_OverlapModel](A3D_OverlapModel-pt-BR). Um modelo apoiado no chão toca o chão, então levante ele alguns centímetros ou deixe `A3D_COLLIDE_MAP` de fora dos flags.

A resposta vem na primeira coisa encontrada, o que faz dela o teste barato antes de colocar algo. Um teste custa cerca de dois microssegundos.

## Exemplo

Impede colocar um móvel dentro de outro móvel ou de um veículo.

```pawn
stock bool:CanPlaceFurniture(modelid, Float:x, Float:y, Float:z, Float:angle, worldid) {
    return !A3D_IsModelColliding(
        modelid,

        x,
        y,
        z + 0.02,

        0.0,
        0.0,
        angle,

        worldid,
        A3D_COLLIDE_STATIC | A3D_COLLIDE_VEHICLES | A3D_COLLIDE_OBJECTS
    );
}
```

## Relacionadas

- [A3D_OverlapModel](A3D_OverlapModel-pt-BR): Acha tudo o que um modelo sobreporia numa posição, como antes de colocar um objeto.
- [A3D_FindRandomPoint](A3D_FindRandomPoint-pt-BR): Acha um lugar aleatório no chão em volta de um ponto onde algo cabe, como um spawn ou um item largado.
- [A3D_CreateStaticObject](A3D_CreateStaticObject-pt-BR): Cria um objeto com física que nunca se move, com a forma da colisão de um modelo.
