[English](A3D_SetCollisionSpeed) | **Español** | [Português](A3D_SetCollisionSpeed-pt-BR) | [Русский](A3D_SetCollisionSpeed-ru)

Fija el impacto más lento de un objeto con física móvil que llama a `A3D_OnCollided`.

```pawn
native bool:A3D_SetCollisionSpeed(Physic:physicid, Float:speed);
```

## Parámetros

| Parámetro | Descripción |
| --- | --- |
| `Physic:physicid` | Objeto con física que se cambia. |
| `Float:speed` | Velocidad en metros por segundo. Empieza en `3dandreas.collision_speed`. |

## Devuelve

- `true` si se fijó la velocidad.
- `false` si `physicid` no es un objeto con física móvil o si `speed` es negativo.

## Observaciones

La velocidad de un impacto es la velocidad con la que los dos cuerpos se acercan a lo largo de la línea del contacto. Una pelota que rueda por el suelo tiene una velocidad de impacto cercana a cero, y una que cae sobre él, su velocidad de caída. Con `0.0`, se llama a [A3D_OnCollided](A3D_OnCollided-es) en cada contacto nuevo en el que los cuerpos se acercan.

## Ejemplo

Solo avisa de los golpes fuertes de una bola de demolición.

```pawn
stock Physic:CreateWreckingBall(Float:x, Float:y, Float:z) {
    new const
        Physic:ball = A3D_CreateSphere(-1, 1.0, x, y, z, 500.0)
    ;

    A3D_SetCollisionSpeed(ball, 4.0);

    return ball;
}
```

## Relacionado

- [A3D_OnCollided](A3D_OnCollided-es): Un objeto con física móvil golpeó algo más rápido que su velocidad de colisión.
- [A3D_SetCollisions](A3D_SetCollisions-es): Elige con qué choca un objeto con física móvil.
