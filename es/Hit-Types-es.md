[English](Hit-Types) | **Español** | [Português](Hit-Types-pt-BR) | [Русский](Hit-Types-ru)

Cada native que encuentra algo da su tipo en un `A3D_HIT` y su id en `hitid`. El callback [A3D_OnCollided](A3D_OnCollided-es) los da para lo que golpeó un objeto móvil.

| Tipo | Valor | `hitid` | `material` |
| --- | --- | --- | --- |
| `A3D_HIT_MAP` | `0` | El modelo del objeto del mapa | La superficie de la parte tocada |
| `A3D_HIT_OBJECT` | `1` | El objeto con física | `0` para esferas y cajas, la superficie del modelo para objetos con forma de modelo |
| `A3D_HIT_STATIC` | `2` | El objeto estático | La superficie de la parte tocada, `0` para cajas y cilindros |
| `A3D_HIT_PLAYER` | `3` | El jugador | `62`, la superficie `PED` |
| `A3D_HIT_VEHICLE` | `4` | El vehículo | `63`, la superficie `CAR` |
| `A3D_HIT_WATER` | `5` | `0` | `0` |
| `A3D_HIT_ACTOR` | `6` | El actor | `62`, la superficie `PED` |

El id de un objeto con física o de un objeto estático necesita recuperar su etiqueta antes de usarse:

```pawn
public A3D_OnCollided(Physic:physicid, A3D_HIT:type, hitid, Float:x, Float:y, Float:z, Float:speed) {
    if (type == A3D_HIT_OBJECT) {
        A3D_SetVelocity(Physic:hitid, 0.0, 0.0, 0.0);
    }

    return 1;
}
```

Un objeto móvil con forma de modelo se mueve con una sola superficie, la de la primera parte de su colisión. Un objeto estático conserva la superficie de cada parte. Consulta [Superficies](Surfaces-es).
