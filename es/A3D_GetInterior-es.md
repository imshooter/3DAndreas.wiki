[English](A3D_GetInterior) | **Español** | [Português](A3D_GetInterior-pt-BR) | [Русский](A3D_GetInterior-ru)

El interior de un objeto con física.

```pawn
native A3D_GetInterior(Physic:physicid);
```

## Parámetros

| Parámetro | Descripción |
| --- | --- |
| `Physic:physicid` | Objeto con física que se lee. |

## Devuelve

- El interior, `-1` para todos los interiores.
- `-1` si `physicid` no es un objeto con física.

## Observaciones

`-1` es tanto un objeto de todos los interiores como la respuesta para un id que no es un objeto con física. [A3D_IsValidObject](A3D_IsValidObject-es) los distingue.

## Relacionado

- [A3D_SetInterior](A3D_SetInterior-es): Lleva un objeto con física, un objeto estático o una zona a otro interior. Un objeto del streamer que lo muestra conserva su propio interior.
- [A3D_GetWorld](A3D_GetWorld-es): El mundo virtual de un objeto con física.
