[English](A3D_GetActorsInSphere) | [Español](A3D_GetActorsInSphere-es) | **Português** | [Русский](A3D_GetActorsInSphere-ru)

Acha os atores a uma certa distância de um ponto, do mais perto para o mais longe.

```pawn
native A3D_GetActorsInSphere(
    Float:x,
    Float:y,
    Float:z,
    Float:radius,
    actors[],
    size = sizeof (actors),
    worldid = -1,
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
| `actors[]` | Os atores encontrados. |  |
| `size` | Espaço em `actors`. | `sizeof (actors)` |
| `worldid` | Mundo virtual dos atores, ou `-1` para qualquer um. | `-1` |
| `bool:sight` | Se o centro precisa enxergar eles, com o mapa e os objetos estáticos no meio. | `false` |

## Retorno

- A quantidade de atores escritos.

## Observações

Atores não têm interior, então só o mundo virtual filtra eles. Com `sight`, a linha do centro até o peito de cada ator precisa estar livre do mapa e dos objetos estáticos. Os atores são escritos do mais perto para o mais longe.

## Exemplo

Os atores perto de um tiro levantam as mãos.

```pawn
public OnPlayerWeaponShot(playerid, WEAPON:weaponid, BULLET_HIT_TYPE:hittype, hitid, Float:fX, Float:fY, Float:fZ) {
    new
        Float:x,
        Float:y,
        Float:z,
        actors[16],
        count
    ;

    GetPlayerPos(playerid, x, y, z);
    count = A3D_GetActorsInSphere(
        x,
        y,
        z,

        15.0,
        actors,

        .worldid = GetPlayerVirtualWorld(playerid)
    );

    for (new i; i != count; ++i) {
        ApplyActorAnimation(actors[i], "SHOP", "SHP_Rob_HandsUp", 4.1, false, true, true, true, 0);
    }

    return 1;
}
```

## Relacionadas

- [A3D_GetActorsInCone](A3D_GetActorsInCone-pt-BR): Acha os atores dentro de um cone, como a visão de um guarda, do mais perto para o mais longe.
- [A3D_GetPlayersInSphere](A3D_GetPlayersInSphere-pt-BR): Acha os jogadores a uma certa distância de um ponto, do mais perto para o mais longe.
