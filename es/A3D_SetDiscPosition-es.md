[English](A3D_SetDiscPosition) | **Español** | [Português](A3D_SetDiscPosition-pt-BR) | [Русский](A3D_SetDiscPosition-ru)

Coloca un disco. Una ejecución deja cada disco donde se detuvo.

```pawn
native bool:A3D_SetDiscPosition(DiscTable:tableid, disc, Float:x, Float:y);
```

## Parámetros

| Parámetro | Descripción |
| --- | --- |
| `DiscTable:tableid` | La mesa. |
| `disc` | El disco. |
| `Float:x` | Su centro, en el eje X de la mesa. |
| `Float:y` | Su centro, en el eje Y. |

## Devuelve

- `true` si se colocó el disco.
- `false` si la mesa o el disco no existen, o si un valor no es un número.

## Observaciones

El lugar no se comprueba contra las bandas ni contra los demás discos, así que un script que coloca un disco a mano lo mantiene separado de ellos.

## Ejemplo

Coloca la bola blanca donde la puso un jugador, salvo que ya haya otra bola allí.

```pawn
stock bool:PlaceCueBall(DiscTable:tableid, cue, count, Float:x, Float:y, Float:radius) {
    new
        Float:otherX,
        Float:otherY
    ;

    for (new i; i != count; ++i) {
        if (i != cue && A3D_IsDiscOnTable(tableid, i) && A3D_GetDiscPosition(tableid, i, otherX, otherY) && VectorSize(otherX - x, otherY - y, 0.0) < radius * 2.0) {
            return false;
        }
    }
    return A3D_SetDiscPosition(tableid, cue, x, y);
}
```

## Relacionado

- [A3D_GetDiscPosition](A3D_GetDiscPosition-es): Dónde está un disco, o dónde cayó.
- [A3D_SetDiscOnTable](A3D_SetDiscOnTable-es): Vuelve a poner un disco en la mesa o lo saca de ella. Una ejecución saca los discos que caen en una tronera.
