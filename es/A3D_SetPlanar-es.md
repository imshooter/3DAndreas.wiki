[English](A3D_SetPlanar) | **Español** | [Português](A3D_SetPlanar-pt-BR) | [Русский](A3D_SetPlanar-ru)

Mantiene un objeto con física móvil a su altura, para que solo se mueva sobre el suelo.

```pawn
native bool:A3D_SetPlanar(Physic:physicid, bool:planar = true);
```

## Parámetros

| Parámetro | Descripción | Por defecto |
| --- | --- | --- |
| `Physic:physicid` | Objeto con física que se cambia. |  |
| `bool:planar` | `true` para mantener su altura, `false` para dejar que vuelva a moverse libremente. | `true` |

## Devuelve

- `true` si se cambió.
- `false` si `physicid` no es un objeto con física móvil.

## Observaciones

Un objeto plano nunca sube ni baja. La gravedad y todo empujón a lo largo del eje Z se ignoran mientras es plano, así que se desliza y rueda en el plano en el que estaba. Sigue girando libremente.

Mantiene sobre una mesa las bolas que nunca deben saltar, o los objetos de un juego en un suelo plano.

## Ejemplo

Un bloque para un juego de mesa que se desliza sobre hielo.

```pawn
stock Physic:CreateSlidingBlock(modelid, Float:x, Float:y, Float:z) {
    new const
        Physic:block = A3D_CreateBox(modelid, 0.1, 0.1, 0.04, x, y, z, 0.0, 0.0, 0.0, 0.2)
    ;

    A3D_SetPlanar(block);
    A3D_SetFriction(block, 0.05);

    return block;
}
```

## Relacionado

- [A3D_SetRollingFriction](A3D_SetRollingFriction-es): Frena un objeto con física móvil una cantidad constante, como una bola que rueda sobre un paño.
- [A3D_SetGravity](A3D_SetGravity-es): Fija con cuánta fuerza cae un objeto con física móvil.
