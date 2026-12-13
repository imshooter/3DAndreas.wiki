[English](A3D_GetWorld) | **Español** | [Português](A3D_GetWorld-pt-BR) | [Русский](A3D_GetWorld-ru)

El mundo virtual de un objeto con física.

```pawn
native A3D_GetWorld(Physic:physicid);
```

## Parámetros

| Parámetro | Descripción |
| --- | --- |
| `Physic:physicid` | Objeto con física que se lee. |

## Devuelve

- El mundo, `-1` para todos los mundos.
- `-1` si `physicid` no es un objeto con física.

## Observaciones

`-1` es tanto un objeto de todos los mundos como la respuesta para un id que no es un objeto con física. [A3D_IsValidObject](A3D_IsValidObject-es) los distingue.

## Relacionado

- [A3D_SetWorld](A3D_SetWorld-es): Lleva un objeto con física, un objeto estático o una zona a otro mundo virtual.
