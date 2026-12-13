[English](A3D_SetWorld) | **Español** | [Português](A3D_SetWorld-pt-BR) | [Русский](A3D_SetWorld-ru)

Lleva un objeto con física, un objeto estático o una zona a otro mundo virtual.

```pawn
native bool:A3D_SetWorld(Physic:physicid, worldid);
```

## Parámetros

| Parámetro | Descripción |
| --- | --- |
| `Physic:physicid` | Objeto con física que se mueve. |
| `worldid` | Mundo virtual, o `-1` para todos los mundos. |

## Devuelve

- `true` si se movió.
- `false` si `physicid` no es un objeto con física.

## Observaciones

Un objeto de un mundo choca con los cuerpos de ese mundo y con los de todos los mundos, `-1`. El mapa pertenece a todos los mundos, salvo a aquellos en los que se quitó un objeto del mapa con [A3D_RemoveBuilding](A3D_RemoveBuilding-es). Las consultas ven un objeto cuando buscan en su mundo o en todos los mundos.

El mundo solo decide los choques. El objeto global que crea el componente aparece en todos los mundos. Para mostrar un objeto en un solo mundo, dale un objeto del streamer de ese mundo con [A3D_AttachDynamicObject](A3D_AttachDynamicObject-es).

Un objeto móvil se despierta cuando cambia su mundo.

## Ejemplo

```pawn
stock MoveBallToPlayerWorld(Physic:ball, playerid) {
    A3D_SetWorld(ball, GetPlayerVirtualWorld(playerid));
}
```

## Relacionado

- [A3D_GetWorld](A3D_GetWorld-es): El mundo virtual de un objeto con física.
- [A3D_SetInterior](A3D_SetInterior-es): Lleva un objeto con física, un objeto estático o una zona a otro interior. Un objeto del streamer que lo muestra conserva su propio interior.
- [A3D_AttachDynamicObject](A3D_AttachDynamicObject-es): Muestra un objeto con física móvil con un objeto del streamer en lugar de un objeto global.
- [A3D_CreateObject](A3D_CreateObject-es): Crea un objeto con física móvil con la forma de la colisión de un modelo, o como lo describe `models.json`.
