[English](A3D_AttachDynamicObject) | **Español** | [Português](A3D_AttachDynamicObject-pt-BR) | [Русский](A3D_AttachDynamicObject-ru)

Muestra un objeto con física móvil con un objeto del streamer en lugar de un objeto global.

El objeto global se destruye, y a partir de ese momento el componente mueve el objeto del streamer.

```pawn
native bool:A3D_AttachDynamicObject(Physic:physicid, objectid);
```

## Parámetros

| Parámetro | Descripción |
| --- | --- |
| `Physic:physicid` | Objeto con física que se muestra. |
| `objectid` | Objeto del streamer que lo sigue. |

## Devuelve

- `true` si el objeto del streamer lo sigue.
- `false` si `physicid` no es un objeto con física móvil.

## Observaciones

Un objeto del streamer se puede limitar a un mundo virtual, a un interior o a algunos jugadores, y el streamer solo lo envía a los jugadores cercanos. Sirve para objetos con física en muchos mundos y en gran cantidad.

El include mueve el objeto del streamer mediante `@A3D_MoveDynamicObject`, una public que declara cuando se incluye después de `streamer.inc`. El componente la llama en el script que creó el objeto con física, así que crea el objeto del streamer también en ese script.

El objeto global del objeto con física, si tenía uno, se destruye. El componente nunca destruye el objeto del streamer. Destrúyelo tú cuando desaparezca el objeto con física, por ejemplo con un id guardado mediante [A3D_SetExtra](A3D_SetExtra-es).

## Ejemplo

Una pelota que solo ven los jugadores de un mundo virtual.

```pawn
#include <open.mp>
#include <streamer>
#include <3DAndreas>

#define BALL_STREAMER_OBJECT (0)

stock Physic:CreateWorldBall(Float:x, Float:y, Float:z, worldid) {
    new
        Physic:ball = A3D_CreateSphere(-1, 0.3, x, y, z, 0.5, worldid),
        objectid
    ;

    if (ball == INVALID_PHYSIC_ID) {
        return INVALID_PHYSIC_ID;
    }

    objectid = CreateDynamicObject(1598, x, y, z, 0.0, 0.0, 0.0, worldid);
    A3D_AttachDynamicObject(ball, objectid);
    A3D_SetExtra(ball, BALL_STREAMER_OBJECT, objectid);

    return ball;
}

stock DestroyWorldBall(Physic:ball) {
    DestroyDynamicObject(A3D_GetExtra(ball, BALL_STREAMER_OBJECT));
    A3D_DestroyObject(ball);
}

main() {}
```

## Relacionado

- [A3D_GetObjectID](A3D_GetObjectID-es): El objeto global que muestra un objeto con física.
- [A3D_SetWorld](A3D_SetWorld-es): Lleva un objeto con física, un objeto estático o una zona a otro mundo virtual.
- [A3D_SetSyncError](A3D_SetSyncError-es): Fija cuánto puede alejarse del cuerpo el objeto que ven los jugadores antes de enviar un nuevo movimiento.
- [A3D_DestroyObject](A3D_DestroyObject-es): Destruye un objeto con física, un objeto estático o una zona, y el objeto global que lo muestra.
