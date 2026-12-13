[English](A3D_StopObject) | **Español** | [Português](A3D_StopObject-pt-BR) | [Русский](A3D_StopObject-ru)

Termina, donde está ahora, el movimiento que `A3D_MoveObject` dio a un objeto estático o a una zona.

```pawn
native bool:A3D_StopObject(Physic:physicid);
```

## Parámetros

| Parámetro | Descripción |
| --- | --- |
| `Physic:physicid` | Objeto estático o zona que se detiene. |

## Devuelve

- `true` si se estaba moviendo.
- `false` si no.

## Observaciones

El cuerpo se queda donde lo dejó el movimiento, y no se llama a [A3D_OnMoved](A3D_OnMoved-es). Lo que estaba encima deja de viajar con él.

## Ejemplo

Detiene un portón a mitad de camino junto con su objeto.

```pawn
stock StopGate(gate, Physic:gateBody) {
    StopObject(gate);
    A3D_StopObject(gateBody);
}
```

## Relacionado

- [A3D_MoveObject](A3D_MoveObject-es): Mueve un objeto estático o una zona en línea recta a una velocidad, como `MoveObject` mueve un objeto, y lo gira por el camino para que llegue con la rotación indicada.
- [A3D_IsMoving](A3D_IsMoving-es): Si un objeto con física móvil está despierto, o si un objeto estático o una zona va de camino con `A3D_MoveObject`.
