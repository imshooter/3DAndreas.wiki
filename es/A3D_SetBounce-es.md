[English](A3D_SetBounce) | **Español** | [Português](A3D_SetBounce-pt-BR) | [Русский](A3D_SetBounce-ru)

Fija cuánto rebota un objeto con física.

Dos objetos que se tocan rebotan según el producto de sus rebotes, y el mapa cuenta como `1.0`. Un objeto estático sin rebote, como el paño de una mesa, anula cualquier rebote sobre él.

```pawn
native bool:A3D_SetBounce(Physic:physicid, Float:bounce);
```

## Parámetros

| Parámetro | Descripción |
| --- | --- |
| `Physic:physicid` | Objeto con física que se cambia. |
| `Float:bounce` | Restitución: `0.0` sin rebote y `1.0` para un rebote perfecto. Empieza en `0.3` para los objetos móviles y en `1.0` para los estáticos y las zonas. |

## Devuelve

- `true` si se fijó el rebote.
- `false` si `physicid` no es un objeto con física.

## Observaciones

El rebote de un contacto es el producto de los rebotes de los dos cuerpos. El mapa, los jugadores, los vehículos y los actores cuentan como `1.0` y no cambian el rebote del objeto. Un objeto estático con rebote `0.0` anula cualquier rebote sobre él.

Los impactos más lentos que `3dandreas.bounce_speed`, `0.1` metros por segundo por defecto, nunca rebotan, así que los objetos en reposo no tiemblan. Consulta [Configuración](Configuration-es).

## Ejemplo

Una pelota que rebota bien en todas partes menos en una colchoneta blanda.

```pawn
public OnGameModeInit() {
    new
        Physic:ball = A3D_CreateSphere(1598, 0.3, 1700.0, -2500.0, 20.0, 0.5),
        Physic:mat = A3D_CreateStaticBox(3.0, 3.0, 0.1, 1700.0, -2500.0, 12.6)
    ;

    A3D_SetBounce(ball, 0.9);
    A3D_SetBounce(mat, 0.0);

    return 1;
}
```

## Relacionado

- [A3D_SetFriction](A3D_SetFriction-es): Fija cuánto se agarra un objeto con física a lo que toca.
- [A3D_SetDamping](A3D_SetDamping-es): Fija lo rápido que un objeto con física móvil pierde velocidad y giro por sí solo.
- [A3D_GetModelPhysics](A3D_GetModelPhysics-es): Encuentra cómo mueve el juego un modelo que se puede derribar, como un cubo de basura o una caja, en los valores que reciben las natives de este include.
