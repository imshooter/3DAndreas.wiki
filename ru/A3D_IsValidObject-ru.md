[English](A3D_IsValidObject) | [Español](A3D_IsValidObject-es) | [Português](A3D_IsValidObject-pt-BR) | **Русский**

Существует ли физический объект, статический объект или зона.

```pawn
native bool:A3D_IsValidObject(Physic:physicid);
```

## Параметры

| Параметр | Описание |
| --- | --- |
| `Physic:physicid` | Физический объект, который нужно проверить. |

## Возвращает

- `true`, если существует.
- `false`, если нет.

## Примечания

Id используются повторно, поэтому действительный id может принадлежать более новому объекту, чем тот, который скрипт сохранил давным-давно. Храните id в переменных, которые сбрасываются при удалении, или помечайте объекты через [A3D_SetExtra](A3D_SetExtra-ru).

## Пример

```pawn
stock bool:IsBallInPlay(Physic:ball) {
    if (!A3D_IsValidObject(ball)) {
        return false;
    }

    return A3D_IsMoving(ball);
}
```

## См. также

- [A3D_DestroyObject](A3D_DestroyObject-ru): Удаляет физический объект, статический объект или зону, а также глобальный объект, который его показывает.
- [A3D_SetExtra](A3D_SetExtra-ru): Сохраняет число на физическом объекте — например, предмет, который он изображает.
