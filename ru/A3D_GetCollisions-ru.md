[English](A3D_GetCollisions) | [Español](A3D_GetCollisions-es) | [Português](A3D_GetCollisions-pt-BR) | **Русский**

С чем сталкивается подвижный физический объект.

```pawn
native A3D_COLLIDE:A3D_GetCollisions(Physic:physicid);
```

## Параметры

| Параметр | Описание |
| --- | --- |
| `Physic:physicid` | Физический объект, который нужно прочитать. |

## Возвращает

- Флаги.
- `0`, если `physicid` — не подвижный физический объект.

## Пример

```pawn
stock bool:CollidesWithPlayers(Physic:physicid) {
    return (A3D_GetCollisions(physicid) & A3D_COLLIDE_PLAYERS) != A3D_COLLIDE:0;
}
```

## См. также

- [A3D_SetCollisions](A3D_SetCollisions-ru): Выбирает, с чем сталкивается подвижный физический объект.
