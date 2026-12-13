[English](A3D_OnLeft) | [Español](A3D_OnLeft-es) | [Português](A3D_OnLeft-pt-BR) | **Русский**

Подвижный физический объект вышел из зоны.

```pawn
public A3D_OnLeft(Physic:zoneid, Physic:physicid)
```

## Параметры

| Параметр | Описание |
| --- | --- |
| `Physic:zoneid` | Зона, из которой он вышел. |
| `Physic:physicid` | Физический объект, который вышел. |

## Примечания

Колбэк приходит, когда объект, бывший внутри зоны, перестаёт с ней пересекаться, — в скрипте, создавшем зону. Объект, удалённый внутри зоны, или зона, удалённая вокруг объекта, ничего не вызывают.

## Пример

Заканчивает раунд, когда мяч покидает поле.

```pawn
static
    Physic:gPitch
;

public OnGameModeInit() {
    gPitch = A3D_CreateZone(40.0, 25.0, 6.0, 1700.0, -2500.0, 15.5);

    return 1;
}

public A3D_OnLeft(Physic:zoneid, Physic:physicid) {
    if (zoneid != gPitch) {
        return 1;
    }

    SendClientMessageToAll(-1, "The ball is out.");
    A3D_SetPosition(physicid, 1700.0, -2500.0, 14.0);
    A3D_SetVelocity(physicid, 0.0, 0.0, 0.0);

    return 1;
}
```

## См. также

- [A3D_OnEntered](A3D_OnEntered-ru): Подвижный физический объект вошёл в зону.
- [A3D_CreateZone](A3D_CreateZone-ru): Создаёт зону в форме коробки, которая сообщает, когда в неё входят и из неё выходят подвижные физические объекты.
- [A3D_CreateZoneSphere](A3D_CreateZoneSphere-ru): Создаёт зону в форме сферы, которая сообщает, когда в неё входят и из неё выходят подвижные физические объекты.
