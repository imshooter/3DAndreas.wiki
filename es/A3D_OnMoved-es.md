[English](A3D_OnMoved) | **Español** | [Português](A3D_OnMoved-pt-BR) | [Русский](A3D_OnMoved-ru)

Un objeto estático o una zona llegó al final del movimiento que le dio `A3D_MoveObject`.

```pawn
public A3D_OnMoved(Physic:physicid)
```

## Parámetros

| Parámetro | Descripción |
| --- | --- |
| `Physic:physicid` | Objeto estático o zona que llegó. |

## Observaciones

El cuerpo queda exactamente donde termina el movimiento, con su rotación. Un movimiento terminado por [A3D_StopObject](A3D_StopObject-es), [A3D_SetPosition](A3D_SetPosition-es) o [A3D_SetRotation](A3D_SetRotation-es) no lo llama.

Se llama en el script que creó el cuerpo.

## Ejemplo

Hace bajar un ascensor en cuanto llega a la azotea.

```pawn
new
    gLift,
    Physic:gLiftBody,
    Float:gLiftX,
    Float:gLiftY,
    Float:gLiftZ
;

public A3D_OnMoved(Physic:physicid) {
    if (physicid == gLiftBody) {
        MoveObject(gLift, gLiftX, gLiftY, gLiftZ, 2.0);
        A3D_MoveObject(gLiftBody, gLiftX, gLiftY, gLiftZ, 2.0);
    }

    return 1;
}
```

## Relacionado

- [A3D_MoveObject](A3D_MoveObject-es): Mueve un objeto estático o una zona en línea recta a una velocidad, como `MoveObject` mueve un objeto, y lo gira por el camino para que llegue con la rotación indicada.
- [A3D_StopObject](A3D_StopObject-es): Termina, donde está ahora, el movimiento que `A3D_MoveObject` dio a un objeto estático o a una zona.
