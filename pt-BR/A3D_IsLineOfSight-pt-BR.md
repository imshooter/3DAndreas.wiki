[English](A3D_IsLineOfSight) | [Español](A3D_IsLineOfSight-es) | **Português** | [Русский](A3D_IsLineOfSight-ru)

Se não há nada entre dois pontos.

Para na primeira coisa que encontra, então é mais barata que a `A3D_RayCast`.

```pawn
native bool:A3D_IsLineOfSight(
    Float:x1,
    Float:y1,
    Float:z1,
    Float:x2,
    Float:y2,
    Float:z2,
    worldid = -1,
    A3D_COLLIDE:flags = A3D_COLLIDE_MAP | A3D_COLLIDE_STATIC,
    interiorid = -1
);
```

## Parâmetros

| Parâmetro | Descrição | Padrão |
| --- | --- | --- |
| `Float:x1` | Primeiro ponto no eixo X. |  |
| `Float:y1` | Primeiro ponto no eixo Y. |  |
| `Float:z1` | Primeiro ponto no eixo Z. |  |
| `Float:x2` | Segundo ponto no eixo X. |  |
| `Float:y2` | Segundo ponto no eixo Y. |  |
| `Float:z2` | Segundo ponto no eixo Z. |  |
| `worldid` | Mundo virtual onde procurar, ou `-1` para todos os mundos. | `-1` |
| `A3D_COLLIDE:flags` | O que bloqueia a visão: o mapa e os objetos estáticos por padrão. | `A3D_COLLIDE_MAP | A3D_COLLIDE_STATIC` |
| `interiorid` | Interior a que se aplica, ou `-1` para todos os interiores. | `-1` |

## Retorno

- `true` quando os pontos se enxergam.
- `false` quando há algo entre eles.

## Observações

Por padrão, só o mapa e os objetos estáticos bloqueiam a visão, porque um jogador ou um veículo no meio raramente esconde alguém por muito tempo. Outros flags adicionam eles. Com `A3D_COLLIDE_WATER`, a superfície da água também bloqueia, então um mergulhador não vê a margem.

A consulta para na primeira coisa que encontra e não calcula o ponto, o que a deixa mais barata que a [A3D_RayCast](A3D_RayCast-pt-BR).

## Exemplo

Diz se um ator guarda enxerga um jogador, de olho a olho.

```pawn
stock bool:DoesGuardSee(actorid, playerid) {
    new
        Float:guardX,
        Float:guardY,
        Float:guardZ,
        Float:x,
        Float:y,
        Float:z
    ;

    GetActorPos(actorid, guardX, guardY, guardZ);
    GetPlayerPos(playerid, x, y, z);

    return A3D_IsLineOfSight(
        guardX,
        guardY,
        guardZ + 0.7,

        x,
        y,
        z + 0.7,

        GetPlayerVirtualWorld(playerid)
    );
}
```

## Relacionadas

- [A3D_RayCast](A3D_RayCast-pt-BR): Acha a primeira coisa que um segmento entre dois pontos acerta.
- [A3D_GetPlayersInCone](A3D_GetPlayersInCone-pt-BR): Acha os jogadores dentro de um cone, como a visão de um guarda ou o espalhamento de uma escopeta, do mais perto para o mais longe.
- [A3D_IsPointOnScreen](A3D_IsPointOnScreen-pt-BR): Se um ponto aparece na tela de um jogador.
