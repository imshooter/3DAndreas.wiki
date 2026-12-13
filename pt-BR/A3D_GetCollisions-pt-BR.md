[English](A3D_GetCollisions) | [Español](A3D_GetCollisions-es) | **Português** | [Русский](A3D_GetCollisions-ru)

Com o que um objeto com física móvel colide.

```pawn
native A3D_COLLIDE:A3D_GetCollisions(Physic:physicid);
```

## Parâmetros

| Parâmetro | Descrição |
| --- | --- |
| `Physic:physicid` | Objeto com física a ler. |

## Retorno

- Os flags.
- `0` quando `physicid` não é um objeto com física móvel.

## Exemplo

```pawn
stock bool:CollidesWithPlayers(Physic:physicid) {
    return (A3D_GetCollisions(physicid) & A3D_COLLIDE_PLAYERS) != A3D_COLLIDE:0;
}
```

## Relacionadas

- [A3D_SetCollisions](A3D_SetCollisions-pt-BR): Escolhe com o que um objeto com física móvel colide.
