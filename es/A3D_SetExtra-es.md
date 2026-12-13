[English](A3D_SetExtra) | **Español** | [Português](A3D_SetExtra-pt-BR) | [Русский](A3D_SetExtra-ru)

Guarda un número en un objeto con física, como el ítem que representa.

```pawn
native bool:A3D_SetExtra(Physic:physicid, slot, value);
```

## Parámetros

| Parámetro | Descripción |
| --- | --- |
| `Physic:physicid` | Objeto con física que se cambia. |
| `slot` | Posición del número, de `0` a `7`, o un `A3D_EXTRA_KEY`. |
| `value` | Número que se guarda. |

## Devuelve

- `true` si se guardó el número.
- `false` si `physicid` no es un objeto con física o si `slot` está fuera de rango.

## Observaciones

Cada objeto con física guarda ocho números, en las posiciones de `0` a `7`, que empiezan en `0` y se borran cuando se destruye el objeto. Permiten que un callback sepa qué representa un objeto sin hacer una búsqueda, como el ítem que es, el jugador que lo lanzó o un objeto del streamer.

Un valor con etiqueta se guarda con `_:` y se lee de vuelta con su etiqueta.

Dos scripts que usan la misma posición se pisan entre sí. Por eso una librería guarda sus números bajo una clave propia, `A3D_EXTRA_KEY(key)`, con una clave como las tres letras de su nombre, igual que `E_STREAMER_CUSTOM` para los ítems del streamer. Un objeto guarda tantas claves como le den los scripts, en una lista que se crea con su primera clave, y [A3D_HasExtra](A3D_HasExtra-es) distingue una clave que vale `0` de una que nunca se asignó.

## Ejemplo

Devuelve un ítem lanzado a su dueño cuando se detiene.

```pawn
#define THROWN_ITEM (0)
#define THROWN_BY (1)

stock Physic:ThrowItem(playerid, itemid, Float:x, Float:y, Float:z) {
    new const
        Physic:item = A3D_CreateBox(1271, 0.7, 0.8, 0.7, x, y, z, 0.0, 0.0, 0.0, 10.0)
    ;

    A3D_SetExtra(item, THROWN_ITEM, itemid);
    A3D_SetExtra(item, THROWN_BY, playerid);

    return item;
}

public A3D_OnStopped(Physic:physicid, Float:x, Float:y, Float:z) {
    SendClientMessage(
        A3D_GetExtra(physicid, THROWN_BY),
        -1,
        "Your item %i landed.", A3D_GetExtra(physicid, THROWN_ITEM)
    );

    return 1;
}
```

## Relacionado

- [A3D_GetExtra](A3D_GetExtra-es): Lee un número guardado en un objeto con física con `A3D_SetExtra`.
- [A3D_HasExtra](A3D_HasExtra-es): Si un objeto con física guarda un número en una posición: siempre para las posiciones de `0` a `7`, y para una clave en cuanto se asigna.
- [A3D_RemoveExtra](A3D_RemoveExtra-es): Olvida un número guardado en un objeto con física: una clave desaparece, y una posición de `0` a `7` vuelve a `0`.
- [A3D_OnCollided](A3D_OnCollided-es): Un objeto con física móvil golpeó algo más rápido que su velocidad de colisión.
- [A3D_OnStopped](A3D_OnStopped-es): Un objeto con física móvil quedó en reposo, o cayó por debajo de `3dandreas.floor` y se detuvo allí.
