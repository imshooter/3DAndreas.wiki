[English](A3D_RemoveExtra) | **Español** | [Português](A3D_RemoveExtra-pt-BR) | [Русский](A3D_RemoveExtra-ru)

Olvida un número guardado en un objeto con física: una clave desaparece, y una posición de `0` a `7` vuelve a `0`.

```pawn
native bool:A3D_RemoveExtra(Physic:physicid, slot);
```

## Parámetros

| Parámetro | Descripción |
| --- | --- |
| `Physic:physicid` | Objeto con física que se cambia. |
| `slot` | Posición del número, de `0` a `7`, o un `A3D_EXTRA_KEY`. |

## Devuelve

- `true` si se olvidó.
- `false` si `physicid` no es un objeto con física o si no guardaba esa clave.

## Observaciones

Destruir el objeto olvida todos los números que guarda, así que un script solo quita una clave de un objeto que sigue existiendo, como una caja que pasa de un trabajo a otro.

## Ejemplo

Libera una caja de un trabajo sin destruirla.

```pawn
#define JOB_KEY A3D_EXTRA_KEY(0x6A6F62)

stock ReleaseCrate(Physic:physicid) {
    A3D_RemoveExtra(physicid, JOB_KEY);
}
```

## Relacionado

- [A3D_SetExtra](A3D_SetExtra-es): Guarda un número en un objeto con física, como el ítem que representa.
- [A3D_HasExtra](A3D_HasExtra-es): Si un objeto con física guarda un número en una posición: siempre para las posiciones de `0` a `7`, y para una clave en cuanto se asigna.
