[English](A3D_GetCollisions) | **Español** | [Português](A3D_GetCollisions-pt-BR) | [Русский](A3D_GetCollisions-ru)

Con qué choca un objeto con física móvil.

```pawn
native A3D_COLLIDE:A3D_GetCollisions(Physic:physicid);
```

## Parámetros

| Parámetro | Descripción |
| --- | --- |
| `Physic:physicid` | Objeto con física que se lee. |

## Devuelve

- Los flags.
- `0` si `physicid` no es un objeto con física móvil.

## Ejemplo

```pawn
stock bool:CollidesWithPlayers(Physic:physicid) {
    return (A3D_GetCollisions(physicid) & A3D_COLLIDE_PLAYERS) != A3D_COLLIDE:0;
}
```

## Relacionado

- [A3D_SetCollisions](A3D_SetCollisions-es): Elige con qué choca un objeto con física móvil.
