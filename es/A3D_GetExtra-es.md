[English](A3D_GetExtra) | **Español** | [Português](A3D_GetExtra-pt-BR) | [Русский](A3D_GetExtra-ru)

Lee un número guardado en un objeto con física con `A3D_SetExtra`.

```pawn
native A3D_GetExtra(Physic:physicid, slot);
```

## Parámetros

| Parámetro | Descripción |
| --- | --- |
| `Physic:physicid` | Objeto con física que se lee. |
| `slot` | Posición del número, de `0` a `7`, o un `A3D_EXTRA_KEY`. |

## Devuelve

- El número, `0` si no se guardó ninguno.
- `0` si `physicid` no es un objeto con física o si `slot` está fuera de rango.

## Observaciones

`0` es tanto un número guardado como la respuesta para un id que no es un objeto con física. Evita que `0` sea uno de los valores con significado, o comprueba el id con [A3D_IsValidObject](A3D_IsValidObject-es).

## Relacionado

- [A3D_SetExtra](A3D_SetExtra-es): Guarda un número en un objeto con física, como el ítem que representa.
