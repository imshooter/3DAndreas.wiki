[English](A3D_SetCollisions) | **Español** | [Português](A3D_SetCollisions-pt-BR) | [Русский](A3D_SetCollisions-ru)

Elige con qué choca un objeto con física móvil.

Las zonas lo ven sea cual sea la elección.

```pawn
native bool:A3D_SetCollisions(Physic:physicid, A3D_COLLIDE:flags);
```

## Parámetros

| Parámetro | Descripción |
| --- | --- |
| `Physic:physicid` | Objeto con física que se cambia. |
| `A3D_COLLIDE:flags` | Con qué choca; `A3D_COLLIDE_ALL` por defecto. |

## Devuelve

- `true` si se cambió.
- `false` si `physicid` no es un objeto con física móvil.

## Observaciones

Dos cuerpos solo chocan cuando cada uno choca con lo que es el otro. Los jugadores, los vehículos, los actores, los objetos estáticos y el mapa chocan con todo, así que deciden solo los flags del objeto móvil. Dos objetos móviles chocan cuando ambos tienen `A3D_COLLIDE_OBJECTS`.

`A3D_COLLIDE_WATER` no tiene efecto aquí. Los objetos nunca chocan con el agua y flotan con [A3D_SetBuoyancy](A3D_SetBuoyancy-es). Las zonas ven un objeto sean cuales sean sus flags. Consulta [Filtros de colisión](Collision-Flags-es).

## Ejemplo

Una pelota que atraviesa jugadores y vehículos pero rebota en el mapa y en otras pelotas.

```pawn
stock Physic:CreateGhostBall(Float:x, Float:y, Float:z) {
    new const
        Physic:ball = A3D_CreateSphere(1598, 0.3, x, y, z, 0.5)
    ;

    A3D_SetCollisions(ball, A3D_COLLIDE_MAP | A3D_COLLIDE_STATIC | A3D_COLLIDE_OBJECTS);

    return ball;
}
```

## Relacionado

- [A3D_GetCollisions](A3D_GetCollisions-es): Con qué choca un objeto con física móvil.
- [A3D_SetCollisionSpeed](A3D_SetCollisionSpeed-es): Fija el impacto más lento de un objeto con física móvil que llama a `A3D_OnCollided`.
- [A3D_SetWorld](A3D_SetWorld-es): Lleva un objeto con física, un objeto estático o una zona a otro mundo virtual.
