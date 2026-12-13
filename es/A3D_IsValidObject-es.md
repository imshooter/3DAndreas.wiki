[English](A3D_IsValidObject) | **Español** | [Português](A3D_IsValidObject-pt-BR) | [Русский](A3D_IsValidObject-ru)

Si existe un objeto con física, un objeto estático o una zona.

```pawn
native bool:A3D_IsValidObject(Physic:physicid);
```

## Parámetros

| Parámetro | Descripción |
| --- | --- |
| `Physic:physicid` | Objeto con física que se comprueba. |

## Devuelve

- `true` si existe.
- `false` si no existe.

## Observaciones

Los ids se reutilizan, así que un id válido puede pertenecer a un objeto más nuevo que el que un script guardó hace tiempo. Guarda los ids en variables que se reinician al destruir, o marca los objetos con [A3D_SetExtra](A3D_SetExtra-es).

## Ejemplo

```pawn
stock bool:IsBallInPlay(Physic:ball) {
    if (!A3D_IsValidObject(ball)) {
        return false;
    }

    return A3D_IsMoving(ball);
}
```

## Relacionado

- [A3D_DestroyObject](A3D_DestroyObject-es): Destruye un objeto con física, un objeto estático o una zona, y el objeto global que lo muestra.
- [A3D_SetExtra](A3D_SetExtra-es): Guarda un número en un objeto con física, como el ítem que representa.
