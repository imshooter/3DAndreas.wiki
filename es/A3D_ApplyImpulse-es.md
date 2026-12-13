[English](A3D_ApplyImpulse) | **Español** | [Português](A3D_ApplyImpulse-pt-BR) | [Русский](A3D_ApplyImpulse-ru)

Empuja un objeto con física móvil a través de su centro de masa.

```pawn
native bool:A3D_ApplyImpulse(Physic:physicid, Float:x, Float:y, Float:z);
```

## Parámetros

| Parámetro | Descripción |
| --- | --- |
| `Physic:physicid` | Objeto con física que se empuja. |
| `Float:x` | Impulso en el eje X, en kilogramos por metro por segundo. |
| `Float:y` | Impulso en el eje Y. |
| `Float:z` | Impulso en el eje Z. |

## Devuelve

- `true` si se aplicó el impulso.
- `false` si `physicid` no es un objeto con física móvil.

## Observaciones

Un impulso cambia la velocidad en el impulso dividido por la masa, así que el mismo empujón lanza lejos una pelota ligera y apenas mueve una caja pesada. Un impulso de `10.0` da 20 metros por segundo a una pelota de medio kilo y medio metro por segundo a una caja de 20 kilos.

El empujón pasa por el centro de masa, así que no añade giro. Despierta el objeto.

## Ejemplo

Un puñetazo que empuja cualquier objeto que golpea.

```pawn
stock Punch(playerid, Physic:physicid) {
    new
        Float:angle
    ;

    GetPlayerFacingAngle(playerid, angle);
    A3D_ApplyImpulse(
        physicid,
        -floatsin(angle, degrees) * 40.0,
        floatcos(angle, degrees) * 40.0,
        10.0
    );
}
```

## Relacionado

- [A3D_SetVelocity](A3D_SetVelocity-es): Fija la velocidad de un objeto con física móvil y lo despierta.
- [A3D_SetAcceleration](A3D_SetAcceleration-es): Empuja un objeto con física móvil con una aceleración constante hasta que se pone en cero.
- [A3D_CreateExplosion](A3D_CreateExplosion-es): Aleja de un punto los objetos con física móviles que lo rodean.
