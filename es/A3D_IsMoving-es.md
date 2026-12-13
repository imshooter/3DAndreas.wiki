[English](A3D_IsMoving) | **Español** | [Português](A3D_IsMoving-pt-BR) | [Русский](A3D_IsMoving-ru)

Si un objeto con física móvil está despierto, o si un objeto estático o una zona va de camino con `A3D_MoveObject`.

```pawn
native bool:A3D_IsMoving(Physic:physicid);
```

## Parámetros

| Parámetro | Descripción |
| --- | --- |
| `Physic:physicid` | Objeto con física que se comprueba. |

## Devuelve

- `true` si se mueve.
- `false` si está en reposo o si `physicid` no es un objeto con física móvil.

## Observaciones

Un objeto se duerme cuando se movió menos de unos tres centímetros por segundo durante medio segundo. Un objeto dormido no cuesta nada de simular y no envía nada a los jugadores. Cuando se duerme se llama a [A3D_OnStopped](A3D_OnStopped-es).

Un empujón, una velocidad nueva, un golpe de algo despierto o que se quite lo que tiene debajo lo despiertan de nuevo.

## Ejemplo

Espera a que se detengan todas las bolas de una mesa antes de la siguiente tirada.

```pawn
static
    Physic:gBalls[16]
;

stock bool:AreBallsResting() {
    for (new i; i != sizeof (gBalls); ++i) {
        if (A3D_IsMoving(gBalls[i])) {
            return false;
        }
    }

    return true;
}
```

## Relacionado

- [A3D_OnStopped](A3D_OnStopped-es): Un objeto con física móvil quedó en reposo, o cayó por debajo de `3dandreas.floor` y se detuvo allí.
- [A3D_GetSpeed](A3D_GetSpeed-es): La velocidad de un objeto con física móvil.
