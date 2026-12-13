[English](Collision-Flags) | **Español** | [Português](Collision-Flags-pt-BR) | [Русский](Collision-Flags-ru)

Los flags de `A3D_COLLIDE` eligen los tipos de cuerpo que ve una consulta y con los que choca un objeto móvil.

| Flag | Valor | Cuerpos |
| --- | --- | --- |
| `A3D_COLLIDE_MAP` | `1` | Los objetos del mapa del juego |
| `A3D_COLLIDE_OBJECTS` | `2` | Objetos con física móviles |
| `A3D_COLLIDE_STATIC` | `4` | Objetos estáticos |
| `A3D_COLLIDE_PLAYERS` | `8` | Jugadores a pie |
| `A3D_COLLIDE_VEHICLES` | `16` | Vehículos |
| `A3D_COLLIDE_WATER` | `32` | La superficie del agua, solo para consultas |
| `A3D_COLLIDE_ACTORS` | `64` | Actores |
| `A3D_COLLIDE_ALL` | `95` | Todos los tipos de cuerpo, sin el agua |

Combina flags con `|` y quita uno de un conjunto con `& ~`:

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

## En las consultas

Cada consulta que recibe `flags` solo ve los cuerpos que indican. Los rayos, los barridos y los solapamientos usan `A3D_COLLIDE_ALL` por defecto. [A3D_IsLineOfSight](A3D_IsLineOfSight-es) y [A3D_FindGround](A3D_FindGround-es) usan `A3D_COLLIDE_MAP | A3D_COLLIDE_STATIC` por defecto. Con `A3D_COLLIDE_WATER`, los rayos, los barridos y las líneas de visión se detienen en el agua. Consulta [Consultas al mundo](World-Queries-es).

## En los objetos móviles

[A3D_SetCollisions](A3D_SetCollisions-es) elige con qué choca un objeto móvil, `A3D_COLLIDE_ALL` por defecto. El flag del agua no tiene efecto ahí, porque los objetos flotan con [A3D_SetBuoyancy](A3D_SetBuoyancy-es). Dos objetos móviles solo chocan cuando ambos tienen `A3D_COLLIDE_OBJECTS`.
