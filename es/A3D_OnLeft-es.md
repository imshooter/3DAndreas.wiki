[English](A3D_OnLeft) | **Español** | [Português](A3D_OnLeft-pt-BR) | [Русский](A3D_OnLeft-ru)

Un objeto con física móvil salió de una zona.

```pawn
public A3D_OnLeft(Physic:zoneid, Physic:physicid)
```

## Parámetros

| Parámetro | Descripción |
| --- | --- |
| `Physic:zoneid` | Zona de la que salió. |
| `Physic:physicid` | Objeto con física que salió. |

## Observaciones

El callback llega cuando un objeto que estaba dentro de una zona deja de solaparse con ella, en el script que creó la zona. Un objeto destruido dentro de una zona, o una zona destruida alrededor de un objeto, no llama a nada.

## Ejemplo

Termina una ronda cuando la pelota sale de la cancha.

```pawn
static
    Physic:gPitch
;

public OnGameModeInit() {
    gPitch = A3D_CreateZone(40.0, 25.0, 6.0, 1700.0, -2500.0, 15.5);

    return 1;
}

public A3D_OnLeft(Physic:zoneid, Physic:physicid) {
    if (zoneid != gPitch) {
        return 1;
    }

    SendClientMessageToAll(-1, "The ball is out.");
    A3D_SetPosition(physicid, 1700.0, -2500.0, 14.0);
    A3D_SetVelocity(physicid, 0.0, 0.0, 0.0);

    return 1;
}
```

## Relacionado

- [A3D_OnEntered](A3D_OnEntered-es): Un objeto con física móvil entró en una zona.
- [A3D_CreateZone](A3D_CreateZone-es): Crea una zona con forma de caja que avisa cuándo entran y salen de ella los objetos con física móviles.
- [A3D_CreateZoneSphere](A3D_CreateZoneSphere-es): Crea una zona con forma de esfera que avisa cuándo entran y salen de ella los objetos con física móviles.
