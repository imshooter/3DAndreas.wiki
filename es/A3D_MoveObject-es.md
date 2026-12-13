[English](A3D_MoveObject) | **Español** | [Português](A3D_MoveObject-pt-BR) | [Русский](A3D_MoveObject-ru)

Mueve un objeto estático o una zona en línea recta a una velocidad, como `MoveObject` mueve un objeto, y lo gira por el camino para que llegue con la rotación indicada.

```pawn
native A3D_MoveObject(
    Physic:physicid,
    Float:x,
    Float:y,
    Float:z,
    Float:speed,
    Float:rx = -1000.0,
    Float:ry = -1000.0,
    Float:rz = -1000.0
);
```

## Parámetros

| Parámetro | Descripción |
| --- | --- |
| `Physic:physicid` | Objeto estático o zona que se mueve. |
| `Float:x` | Posición de destino en el eje X. |
| `Float:y` | Posición de destino en el eje Y. |
| `Float:z` | Posición de destino en el eje Z. |
| `Float:speed` | Velocidad en metros por segundo. |
| `Float:rx` | Rotación que alcanzar en el eje X, o `-1000.0` para conservarla. Por defecto, `-1000.0`. |
| `Float:ry` | Rotación que alcanzar en el eje Y, o `-1000.0` para conservarla. Por defecto, `-1000.0`. |
| `Float:rz` | Rotación que alcanzar en el eje Z, o `-1000.0` para conservarla. Por defecto, `-1000.0`. |

## Devuelve

- Los milisegundos que dura el movimiento.
- `0` si el cuerpo ya está allí y toma la rotación al instante, si `physicid` no es un objeto estático ni una zona, o si la velocidad no es mayor que cero.

## Observaciones

El cuerpo se mueve como un cuerpo cinemático: lo que está encima viaja con él, lo que se cruza en su camino es empujado, y nada lo detiene. Úsalo junto con `MoveObject` o `MoveDynamicObject` y la misma velocidad para dar colisión a un portón o a un ascensor.

[A3D_SetPosition](A3D_SetPosition-es) y [A3D_SetRotation](A3D_SetRotation-es) terminan el movimiento donde está el cuerpo, y [A3D_StopObject](A3D_StopObject-es) lo termina sin moverlo. [A3D_IsMoving](A3D_IsMoving-es) es `true` mientras el movimiento está en curso, y [A3D_OnMoved](A3D_OnMoved-es) se llama cuando llega.

## Ejemplo

Un ascensor que sube cajas y jugadores a la azotea junto con su objeto.

```pawn
new
    gLift,
    Physic:gLiftBody
;

stock CreateLift(Float:x, Float:y, Float:z) {
    gLift = CreateObject(3095, x, y, z, 0.0, 0.0, 0.0);
    gLiftBody = A3D_CreateStaticObject(3095, x, y, z);
}

stock RaiseLift(Float:x, Float:y, Float:z) {
    MoveObject(gLift, x, y, z, 2.0);
    A3D_MoveObject(gLiftBody, x, y, z, 2.0);
}
```

## Relacionado

- [A3D_StopObject](A3D_StopObject-es): Termina, donde está ahora, el movimiento que `A3D_MoveObject` dio a un objeto estático o a una zona.
- [A3D_OnMoved](A3D_OnMoved-es): Un objeto estático o una zona llegó al final del movimiento que le dio `A3D_MoveObject`.
- [A3D_IsMoving](A3D_IsMoving-es): Si un objeto con física móvil está despierto, o si un objeto estático o una zona va de camino con `A3D_MoveObject`.
- [A3D_CreateStaticObject](A3D_CreateStaticObject-es): Crea un objeto con física que nunca se mueve, con la forma de la colisión de un modelo.
