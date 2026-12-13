[English](A3D_SetFriction) | **Español** | [Português](A3D_SetFriction-pt-BR) | [Русский](A3D_SetFriction-ru)

Fija cuánto se agarra un objeto con física a lo que toca.

```pawn
native bool:A3D_SetFriction(Physic:physicid, Float:friction);
```

## Parámetros

| Parámetro | Descripción |
| --- | --- |
| `Physic:physicid` | Objeto con física que se cambia. |
| `Float:friction` | Fricción: `0.0` para el hielo y cerca de `1.0` para la goma. Empieza en `0.5`. |

## Devuelve

- `true` si se fijó la fricción.
- `false` si `physicid` no es un objeto con física.

## Observaciones

La fricción de un contacto es la raíz cuadrada del producto de las fricciones de los dos cuerpos. El mapa, los jugadores, los vehículos y los actores tienen `0.2`, así que un objeto de `0.5` se desliza sobre el mapa con cerca de `0.32`. Un objeto de `0.0` se desliza sobre todo como sobre hielo.

Funciona en todos los objetos con física, también los estáticos, lo que permite hacer suelos y rampas resbaladizos.

## Ejemplo

Una rampa helada por la que se deslizan las cajas.

```pawn
public OnGameModeInit() {
    new const
        Physic:ramp = A3D_CreateStaticBox(4.0, 10.0, 0.3, 1700.0, -2470.0, 14.5, 20.0, 0.0, 0.0)
    ;

    A3D_SetFriction(ramp, 0.0);

    return 1;
}
```

## Relacionado

- [A3D_SetBounce](A3D_SetBounce-es): Fija cuánto rebota un objeto con física.
- [A3D_SetRollingFriction](A3D_SetRollingFriction-es): Frena un objeto con física móvil una cantidad constante, como una bola que rueda sobre un paño.
- [A3D_SetDamping](A3D_SetDamping-es): Fija lo rápido que un objeto con física móvil pierde velocidad y giro por sí solo.
