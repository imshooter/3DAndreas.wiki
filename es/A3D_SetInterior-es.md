[English](A3D_SetInterior) | **Español** | [Português](A3D_SetInterior-pt-BR) | [Русский](A3D_SetInterior-ru)

Lleva un objeto con física, un objeto estático o una zona a otro interior. Un objeto del streamer que lo muestra conserva su propio interior.

```pawn
native bool:A3D_SetInterior(Physic:physicid, interiorid);
```

## Parámetros

| Parámetro | Descripción |
| --- | --- |
| `Physic:physicid` | Objeto con física que se mueve. |
| `interiorid` | Interior, o `-1` para todos los interiores. |

## Devuelve

- `true` si se movió.
- `false` si `physicid` no es un objeto con física.

## Observaciones

Un objeto de un interior choca con los cuerpos de ese interior y con los de todos los interiores, `-1`, en el mismo mundo. Cada pieza del mapa conserva el interior que le da el juego, así que una caja del interior 5 solo cae sobre los suelos del interior 5. Los actores y el agua no tienen interior y se encuentran con todos.

Dos casas construidas en el mismo interior en dos mundos nunca comparten cuerpos, y dos interiores en el mismo lugar de un mundo tampoco.

El interior solo decide los choques. Un objeto del streamer dado con [A3D_AttachDynamicObject](A3D_AttachDynamicObject-es) conserva su propio interior, así que cambia los dos.

Un objeto móvil se despierta cuando cambia su interior.

## Ejemplo

```pawn
stock MoveBallToPlayerInterior(Physic:ball, playerid) {
    A3D_SetWorld(ball, GetPlayerVirtualWorld(playerid));
    A3D_SetInterior(ball, GetPlayerInterior(playerid));
}
```

## Relacionado

- [A3D_GetInterior](A3D_GetInterior-es): El interior de un objeto con física.
- [A3D_SetWorld](A3D_SetWorld-es): Lleva un objeto con física, un objeto estático o una zona a otro mundo virtual.
- [A3D_AttachDynamicObject](A3D_AttachDynamicObject-es): Muestra un objeto con física móvil con un objeto del streamer en lugar de un objeto global.
