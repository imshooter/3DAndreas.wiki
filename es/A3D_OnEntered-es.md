[English](A3D_OnEntered) | **Español** | [Português](A3D_OnEntered-pt-BR) | [Русский](A3D_OnEntered-ru)

Un objeto con física móvil entró en una zona.

```pawn
public A3D_OnEntered(Physic:zoneid, Physic:physicid)
```

## Parámetros

| Parámetro | Descripción |
| --- | --- |
| `Physic:zoneid` | Zona en la que entró. |
| `Physic:physicid` | Objeto con física que entró. |

## Observaciones

Solo los objetos con física móviles entran en las zonas, en el mundo virtual de la zona. El callback se llama en el script que creó la zona, después del paso en el que el objeto empezó a solaparse con ella. Un objeto que queda en reposo dentro de una zona sigue dentro, y despertarse dentro no llama a nada. Una zona creada o movida sobre un objeto lo llama en el siguiente paso.

## Ejemplo

```pawn
static
    Physic:gBasket
;

public OnGameModeInit() {
    gBasket = A3D_CreateZoneSphere(0.2, 1700.0, -2500.0, 15.6);

    return 1;
}

public A3D_OnEntered(Physic:zoneid, Physic:physicid) {
    if (zoneid == gBasket) {
        SendClientMessageToAll(-1, "Two points!");
    }

    return 1;
}
```

## Relacionado

- [A3D_OnLeft](A3D_OnLeft-es): Un objeto con física móvil salió de una zona.
- [A3D_CreateZone](A3D_CreateZone-es): Crea una zona con forma de caja que avisa cuándo entran y salen de ella los objetos con física móviles.
- [A3D_CreateZoneSphere](A3D_CreateZoneSphere-es): Crea una zona con forma de esfera que avisa cuándo entran y salen de ella los objetos con física móviles.
