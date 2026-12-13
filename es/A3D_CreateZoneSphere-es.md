[English](A3D_CreateZoneSphere) | **Español** | [Português](A3D_CreateZoneSphere-pt-BR) | [Русский](A3D_CreateZoneSphere-ru)

Crea una zona con forma de esfera que avisa cuándo entran y salen de ella los objetos con física móviles.

```pawn
native Physic:A3D_CreateZoneSphere(
    Float:radius,
    Float:x,
    Float:y,
    Float:z,
    worldid = -1,
    interiorid = -1
);
```

## Parámetros

| Parámetro | Descripción | Por defecto |
| --- | --- | --- |
| `Float:radius` | Radio de la esfera. |  |
| `Float:x` | Posición en el eje X. |  |
| `Float:y` | Posición en el eje Y. |  |
| `Float:z` | Posición en el eje Z. |  |
| `worldid` | Mundo virtual que vigila, o `-1` para todos los mundos. | `-1` |
| `interiorid` | Interior al que pertenece, o `-1` para todos los interiores. | `-1` |

## Devuelve

- La zona.
- `INVALID_PHYSIC_ID` si el radio no es positivo o si el mundo está lleno.

## Observaciones

Lo mismo que [A3D_CreateZone](A3D_CreateZone-es), con forma de esfera, que sirve para hoyos y troneras.

## Ejemplo

Saca una bola de la mesa cuando cae en una tronera.

```pawn
static
    Physic:gPocket
;

public OnGameModeInit() {
    gPocket = A3D_CreateZoneSphere(0.08, 1701.1, -2499.4, 13.4);

    return 1;
}

public A3D_OnEntered(Physic:zoneid, Physic:physicid) {
    if (zoneid != gPocket) {
        return 1;
    }

    A3D_DestroyObject(physicid);

    return 1;
}
```

## Relacionado

- [A3D_CreateZone](A3D_CreateZone-es): Crea una zona con forma de caja que avisa cuándo entran y salen de ella los objetos con física móviles.
- [A3D_OnEntered](A3D_OnEntered-es): Un objeto con física móvil entró en una zona.
- [A3D_OnLeft](A3D_OnLeft-es): Un objeto con física móvil salió de una zona.
