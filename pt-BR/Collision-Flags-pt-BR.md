[English](Collision-Flags) | [Español](Collision-Flags-es) | **Português** | [Русский](Collision-Flags-ru)

Os flags de `A3D_COLLIDE` escolhem os tipos de corpo que uma consulta enxerga e com os quais um objeto móvel colide.

| Flag | Valor | Corpos |
| --- | --- | --- |
| `A3D_COLLIDE_MAP` | `1` | Os objetos do mapa do jogo |
| `A3D_COLLIDE_OBJECTS` | `2` | Objetos com física móveis |
| `A3D_COLLIDE_STATIC` | `4` | Objetos estáticos |
| `A3D_COLLIDE_PLAYERS` | `8` | Jogadores a pé |
| `A3D_COLLIDE_VEHICLES` | `16` | Veículos |
| `A3D_COLLIDE_WATER` | `32` | A superfície da água, só para consultas |
| `A3D_COLLIDE_ACTORS` | `64` | Atores |
| `A3D_COLLIDE_ALL` | `95` | Todos os tipos de corpo, sem a água |

Combine flags com `|` e tire um de um conjunto com `& ~`:

```pawn
new const
    A3D_COLLIDE:sight = A3D_COLLIDE_MAP | A3D_COLLIDE_STATIC | A3D_COLLIDE_VEHICLES
;
new const
    A3D_COLLIDE:noPlayers = A3D_COLLIDE_ALL & ~A3D_COLLIDE_PLAYERS
;
new const
    A3D_COLLIDE:wet = A3D_COLLIDE_ALL | A3D_COLLIDE_WATER
;
```

## Nas consultas

Toda consulta que recebe `flags` só enxerga os corpos que eles indicam. Raios, varreduras e sobreposições usam `A3D_COLLIDE_ALL` por padrão. A [A3D_IsLineOfSight](A3D_IsLineOfSight-pt-BR) e a [A3D_FindGround](A3D_FindGround-pt-BR) usam `A3D_COLLIDE_MAP | A3D_COLLIDE_STATIC` por padrão. Com `A3D_COLLIDE_WATER`, raios, varreduras e linhas de visão param na água. Veja [Consultas ao mundo](World-Queries-pt-BR).

## Nos objetos móveis

A [A3D_SetCollisions](A3D_SetCollisions-pt-BR) escolhe com o que um objeto móvel colide, `A3D_COLLIDE_ALL` por padrão. O flag da água não faz efeito ali, porque os objetos boiam com a [A3D_SetBuoyancy](A3D_SetBuoyancy-pt-BR). Dois objetos móveis só colidem quando os dois têm `A3D_COLLIDE_OBJECTS`.
