[English](A3D_OverlapSphere) | [Español](A3D_OverlapSphere-es) | **Português** | [Русский](A3D_OverlapSphere-ru)

Acha tudo o que uma esfera sobrepõe.

```pawn
native A3D_OverlapSphere(
    Float:x,
    Float:y,
    Float:z,
    Float:radius,
    A3D_HIT:types[],
    hitids[],
    size = sizeof (hitids),
    worldid = -1,
    A3D_COLLIDE:flags = A3D_COLLIDE_ALL,
    interiorid = -1
);
```

## Parâmetros

| Parâmetro | Descrição | Padrão |
| --- | --- | --- |
| `Float:x` | Centro no eixo X. |  |
| `Float:y` | Centro no eixo Y. |  |
| `Float:z` | Centro no eixo Z. |  |
| `Float:radius` | Raio da esfera. |  |
| `A3D_HIT:types[]` | O que é cada coisa encontrada. |  |
| `hitids[]` | Qual é cada coisa encontrada, como o `hitid` da `A3D_RayCast`. |  |
| `size` | Espaço em cada array. | `sizeof (hitids)` |
| `worldid` | Mundo virtual onde procurar, ou `-1` para todos os mundos. | `-1` |
| `A3D_COLLIDE:flags` | O que pode ser encontrado. | `A3D_COLLIDE_ALL` |
| `interiorid` | Interior a que se aplica, ou `-1` para todos os interiores. | `-1` |

## Retorno

- A quantidade de coisas escritas.

## Observações

Cada corpo encontrado é escrito uma vez, sem ordem definida. Um objeto do mapa é escrito como o modelo dele, então dois objetos do mapa do mesmo modelo escrevem esse modelo os dois. Jogadores só são encontrados a pé, e zonas nunca. Veja [Tipos de acerto](Hit-Types-pt-BR).

Para achar jogadores, veículos ou atores perto de um ponto, a [A3D_GetPlayersInSphere](A3D_GetPlayersInSphere-pt-BR) e as parecidas medem a partir da posição deles e ordenam pela distância.

## Exemplo

Conta os objetos com física a menos de dois metros de um jogador.

```pawn
stock CountObjectsAround(playerid) {
    new
        Float:x,
        Float:y,
        Float:z,
        A3D_HIT:types[32],
        hitids[32]
    ;

    GetPlayerPos(playerid, x, y, z);

    return A3D_OverlapSphere(
        x,
        y,
        z,

        2.0,
        types,
        hitids,

        .worldid = GetPlayerVirtualWorld(playerid),
        .flags = A3D_COLLIDE_OBJECTS
    );
}
```

## Relacionadas

- [A3D_OverlapBox](A3D_OverlapBox-pt-BR): Acha tudo o que uma caixa sobrepõe, como o espaço que um veículo ou um objeto precisa.
- [A3D_OverlapModel](A3D_OverlapModel-pt-BR): Acha tudo o que um modelo sobreporia numa posição, como antes de colocar um objeto.
- [A3D_GetPlayersInSphere](A3D_GetPlayersInSphere-pt-BR): Acha os jogadores a uma certa distância de um ponto, do mais perto para o mais longe.
- [A3D_CreateExplosion](A3D_CreateExplosion-pt-BR): Empurra para longe de um ponto os objetos com física móveis em volta dele.
