[English](A3D_SetAcceleration) | **Español** | [Português](A3D_SetAcceleration-pt-BR) | [Русский](A3D_SetAcceleration-ru)

Empuja un objeto con física móvil con una aceleración constante hasta que se pone en cero.

```pawn
native bool:A3D_SetAcceleration(Physic:physicid, Float:ax, Float:ay, Float:az);
```

## Parámetros

| Parámetro | Descripción |
| --- | --- |
| `Physic:physicid` | Objeto con física que se empuja. |
| `Float:ax` | Aceleración en el eje X, en metros por segundo al cuadrado. |
| `Float:ay` | Aceleración en el eje Y. |
| `Float:az` | Aceleración en el eje Z. |

## Devuelve

- `true` si se fijó la aceleración.
- `false` si `physicid` no es un objeto con física móvil.

## Observaciones

La aceleración se aplica en cada paso, además de la gravedad, hasta que se pone en `0.0`, `0.0`, `0.0`. Actúa como una fuerza igual a la masa por la aceleración, así que todos los objetos alcanzan la misma aceleración sea cual sea su masa. Un objeto acelerado nunca queda en reposo.

Sirve para viento, una cinta transportadora o un cohete.

## Ejemplo

Hace que el viento se lleve un globo hacia el este.

```pawn
stock Physic:LaunchBalloon(Float:x, Float:y, Float:z) {
    new const
        Physic:balloon = A3D_CreateSphere(-1, 0.4, x, y, z, 0.1)
    ;

    A3D_SetGravity(balloon, -0.5);
    A3D_SetAcceleration(balloon, 1.5, 0.0, 0.0);

    return balloon;
}
```

## Relacionado

- [A3D_ApplyImpulse](A3D_ApplyImpulse-es): Empuja un objeto con física móvil a través de su centro de masa.
- [A3D_SetGravity](A3D_SetGravity-es): Fija con cuánta fuerza cae un objeto con física móvil.
- [A3D_SetVelocity](A3D_SetVelocity-es): Fija la velocidad de un objeto con física móvil y lo despierta.
