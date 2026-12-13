[English](A3D_OnEntered) | [Español](A3D_OnEntered-es) | [Português](A3D_OnEntered-pt-BR) | **Русский**

Подвижный физический объект вошёл в зону.

```pawn
public A3D_OnEntered(Physic:zoneid, Physic:physicid)
```

## Параметры

| Параметр | Описание |
| --- | --- |
| `Physic:zoneid` | Зона, в которую он вошёл. |
| `Physic:physicid` | Физический объект, который вошёл. |

## Примечания

В зоны входят только подвижные физические объекты, в виртуальном мире зоны. Колбэк вызывается в скрипте, создавшем зону, после шага, на котором объект начал с ней пересекаться. Объект, остановившийся внутри зоны, остаётся в ней, и пробуждение внутри ничего не вызывает. Зона, созданная или сдвинутая поверх объекта, вызывает колбэк на следующем шаге.

## Пример

```pawn
static
    Physic:gBasket
;

public OnGameModeInit() {
    gBasket = A3D_CreateZoneSphere(0.2, 1700.0, -2500.0, 15.6);

    return 1;
}

public A3D_OnEntered(Physic:zoneid, Physic:physicid) {
    if (zoneid == gBasket) {
        SendClientMessageToAll(-1, "Two points!");
    }

    return 1;
}
```

## См. также

- [A3D_OnLeft](A3D_OnLeft-ru): Подвижный физический объект вышел из зоны.
- [A3D_CreateZone](A3D_CreateZone-ru): Создаёт зону в форме коробки, которая сообщает, когда в неё входят и из неё выходят подвижные физические объекты.
- [A3D_CreateZoneSphere](A3D_CreateZoneSphere-ru): Создаёт зону в форме сферы, которая сообщает, когда в неё входят и из неё выходят подвижные физические объекты.
