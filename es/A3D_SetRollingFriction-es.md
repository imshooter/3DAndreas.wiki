[English](A3D_SetRollingFriction) | **Español** | [Português](A3D_SetRollingFriction-pt-BR) | [Русский](A3D_SetRollingFriction-ru)

Frena un objeto con física móvil una cantidad constante, como una bola que rueda sobre un paño.

Solo se reduce la velocidad a lo largo del suelo. Se suma a la fricción y a la amortiguación.

```pawn
native bool:A3D_SetRollingFriction(Physic:physicid, Float:deceleration);
```

## Parámetros

| Parámetro | Descripción |
| --- | --- |
| `Physic:physicid` | Objeto con física que se cambia. |
| `Float:deceleration` | Velocidad perdida por segundo, en metros por segundo al cuadrado. Empieza en `0.0`. |

## Devuelve

- `true` si se fijó la fricción.
- `false` si `physicid` no es un objeto con física móvil o si `deceleration` es negativo.

## Observaciones

La fricción de un contacto solo se opone al deslizamiento. Una bola que rueda sin deslizar sigue rodando para siempre salvo que algo la frene, y la amortiguación frena mucho más a las bolas rápidas que a las lentas. Una fricción de rodadura quita la misma velocidad cada segundo, como una bola sobre un paño o sobre césped que rueda un rato y luego se detiene.

Solo se reduce la velocidad a lo largo del suelo, y el giro con ella. También actúa mientras el objeto vuela, así que sirve para objetos que se quedan en el suelo.

## Ejemplo

Una bola de billar que se detiene tras unos segundos rodando.

```pawn
stock Physic:CreatePoolBall(modelid, Float:x, Float:y, Float:z) {
    new const
        Physic:ball = A3D_CreateSphere(modelid, 0.04, x, y, z, 0.17)
    ;

    A3D_SetRollingFriction(ball, 0.3);
    A3D_SetPlanar(ball);
    A3D_SetSyncError(ball, 0.02);

    return ball;
}
```

## Relacionado

- [A3D_SetFriction](A3D_SetFriction-es): Fija cuánto se agarra un objeto con física a lo que toca.
- [A3D_SetDamping](A3D_SetDamping-es): Fija lo rápido que un objeto con física móvil pierde velocidad y giro por sí solo.
- [A3D_SetPlanar](A3D_SetPlanar-es): Mantiene un objeto con física móvil a su altura, para que solo se mueva sobre el suelo.
