[English](A3D_SetGravity) | **Español** | [Português](A3D_SetGravity-pt-BR) | [Русский](A3D_SetGravity-ru)

Fija con cuánta fuerza cae un objeto con física móvil.

```pawn
native bool:A3D_SetGravity(Physic:physicid, Float:gravity);
```

## Parámetros

| Parámetro | Descripción |
| --- | --- |
| `Physic:physicid` | Objeto con física que se cambia. |
| `Float:gravity` | Gravedad en metros por segundo al cuadrado. Empieza en `9.81`, y `0.0` flota. |

## Devuelve

- `true` si se fijó la gravedad.
- `false` si `physicid` no es un objeto con física móvil.

## Observaciones

Todos los objetos móviles empiezan con la gravedad del juego, `9.81`. Una gravedad de `0.0` hace que un objeto flote como en el espacio, y una negativa lo hace subir como un globo. La amortiguación lo sigue frenando.

## Ejemplo

```pawn
stock Physic:CreateFloatingBall(Float:x, Float:y, Float:z) {
    new const
        Physic:ball = A3D_CreateSphere(1598, 0.3, x, y, z, 0.5)
    ;

    A3D_SetGravity(ball, 0.0);

    return ball;
}
```

## Relacionado

- [A3D_SetAcceleration](A3D_SetAcceleration-es): Empuja un objeto con física móvil con una aceleración constante hasta que se pone en cero.
- [A3D_SetPlanar](A3D_SetPlanar-es): Mantiene un objeto con física móvil a su altura, para que solo se mueva sobre el suelo.
- [A3D_PredictTrajectory](A3D_PredictTrajectory-es): Sigue algo lanzado, como una granada, y encuentra dónde cae primero.
