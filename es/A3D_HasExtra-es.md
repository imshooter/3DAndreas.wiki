[English](A3D_HasExtra) | **Español** | [Português](A3D_HasExtra-pt-BR) | [Русский](A3D_HasExtra-ru)

Si un objeto con física guarda un número en una posición: siempre para las posiciones de `0` a `7`, y para una clave en cuanto se asigna.

```pawn
native bool:A3D_HasExtra(Physic:physicid, slot);
```

## Parámetros

| Parámetro | Descripción |
| --- | --- |
| `Physic:physicid` | Objeto con física que se lee. |
| `slot` | Posición del número, de `0` a `7`, o un `A3D_EXTRA_KEY`. |

## Devuelve

- `true` si el objeto guarda un número allí.
- `false` si no guarda ninguno o si `physicid` no es un objeto con física.

## Observaciones

[A3D_GetExtra](A3D_GetExtra-es) lee `0` para una clave que nunca se asignó, así que una librería pregunta esto primero cuando `0` es uno de los valores que guarda, como el primer id de sus registros. Todos los objetos con física pasan por los mismos callbacks, y las claves dicen cuáles creó una librería.

## Ejemplo

Encuentra la caja que tocó un rayo, si tocó alguna.

```pawn
#define CRATE_KEY A3D_EXTRA_KEY(0x637274)

stock GetPhysicCrate(Physic:physicid) {
    if (!A3D_HasExtra(physicid, CRATE_KEY)) {
        return -1;
    }

    return A3D_GetExtra(physicid, CRATE_KEY);
}
```

## Relacionado

- [A3D_SetExtra](A3D_SetExtra-es): Guarda un número en un objeto con física, como el ítem que representa.
- [A3D_GetExtra](A3D_GetExtra-es): Lee un número guardado en un objeto con física con `A3D_SetExtra`.
- [A3D_RemoveExtra](A3D_RemoveExtra-es): Olvida un número guardado en un objeto con física: una clave desaparece, y una posición de `0` a `7` vuelve a `0`.
