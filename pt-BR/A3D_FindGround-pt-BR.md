[English](A3D_FindGround) | [Español](A3D_FindGround-es) | **Português** | [Русский](A3D_FindGround-ru)

Acha o chão embaixo de um ponto.

Olha para baixo a partir do ponto, então embaixo de uma ponte ou dentro de um prédio ele acha o piso de baixo, e não o teto de cima.

```pawn
native bool:A3D_FindGround(
    Float:x,
    Float:y,
    Float:z,
    &Float:groundZ,
    worldid = -1,
    A3D_COLLIDE:flags = A3D_COLLIDE_MAP | A3D_COLLIDE_STATIC,
    Float:depth = 1000.0,
    interiorid = -1
);
```

## Parâmetros

| Parâmetro | Descrição | Padrão |
| --- | --- | --- |
| `Float:x` | Ponto no eixo X. |  |
| `Float:y` | Ponto no eixo Y. |  |
| `Float:z` | Ponto no eixo Z, onde a busca começa. |  |
| `&Float:groundZ` | Altura do chão. |  |
| `worldid` | Mundo virtual onde procurar, ou `-1` para todos os mundos. | `-1` |
| `A3D_COLLIDE:flags` | O que conta como chão: o mapa e os objetos estáticos por padrão. | `A3D_COLLIDE_MAP | A3D_COLLIDE_STATIC` |
| `Float:depth` | Até onde procurar para baixo. | `1000.0` |
| `interiorid` | Interior a que se aplica, ou `-1` para todos os interiores. | `-1` |

## Retorno

- `true` quando o chão foi encontrado.
- `false` quando não há nada embaixo dentro de `depth`.

## Observações

A busca desce em linha reta a partir do ponto, então comece um pouco acima de onde o chão deve estar, como a posição de um jogador. Uma busca lá do alto do céu acha telhados, pontes e os interiores que o jogo coloca no céu antes do chão.

Desde a 0.8.6, o mapa é lido de colunas que uma thread preenche depois que o servidor está rodando, em cerca de um microssegundo e tão exatas quanto um raio. Corpos estáticos e os outros tipos em `flags` ainda vêm do mundo da física, e enquanto as colunas não ficam prontas a busca é um raio.

O `CA_FindZ_For2DCoord` do ColAndreas procura de uma altura de `700.0` até `-1000.0`. A mesma busca aqui é um ponto em `700.0` com `depth` de `1700.0` e `A3D_COLLIDE_MAP` como flags.

## Exemplo

Coloca um objeto no chão embaixo de um jogador, apoiado no ponto mais baixo dele.

```pawn
stock DropModel(playerid, modelid) {
    new
        Float:x,
        Float:y,
        Float:z,
        Float:groundZ,
        Float:minX,
        Float:minY,
        Float:minZ,
        Float:maxX,
        Float:maxY,
        Float:maxZ
    ;

    GetPlayerPos(playerid, x, y, z);

    if (!A3D_FindGround(x, y, z, groundZ, GetPlayerVirtualWorld(playerid))) {
        return INVALID_OBJECT_ID;
    }

    A3D_GetModelBoundingBox(modelid, minX, minY, minZ, maxX, maxY, maxZ);

    return CreateObject(modelid, x, y, groundZ - minZ, 0.0, 0.0, 0.0);
}
```

## Relacionadas

- [A3D_RayCast](A3D_RayCast-pt-BR): Acha a primeira coisa que um segmento entre dois pontos acerta.
- [A3D_FindRandomPoint](A3D_FindRandomPoint-pt-BR): Acha um lugar aleatório no chão em volta de um ponto onde algo cabe, como um spawn ou um item largado.
- [A3D_GetModelBoundingBox](A3D_GetModelBoundingBox-pt-BR): Acha a caixa que contém um modelo, em volta da posição dele.
