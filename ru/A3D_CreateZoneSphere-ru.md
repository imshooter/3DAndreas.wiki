[English](A3D_CreateZoneSphere) | [Español](A3D_CreateZoneSphere-es) | [Português](A3D_CreateZoneSphere-pt-BR) | **Русский**

Создаёт зону в форме сферы, которая сообщает, когда в неё входят и из неё выходят подвижные физические объекты.

```pawn
native Physic:A3D_CreateZoneSphere(
    Float:radius,
    Float:x,
    Float:y,
    Float:z,
    worldid = -1,
    interiorid = -1
);
```

## Параметры

| Параметр | Описание | По умолчанию |
| --- | --- | --- |
| `Float:radius` | Радиус сферы. |  |
| `Float:x` | Позиция по оси X. |  |
| `Float:y` | Позиция по оси Y. |  |
| `Float:z` | Позиция по оси Z. |  |
| `worldid` | Виртуальный мир, за которым она следит, или `-1` для всех миров. | `-1` |
| `interiorid` | Интерьер, к которому она относится, или `-1` для всех интерьеров. | `-1` |

## Возвращает

- Зону.
- `INVALID_PHYSIC_ID`, если радиус не положительный или мир заполнен.

## Примечания

То же, что [A3D_CreateZone](A3D_CreateZone-ru), но в форме сферы, — подходит для лунок и луз.

## Пример

Убирает шар со стола, когда он падает в лузу.

```pawn
static
    Physic:gPocket
;

public OnGameModeInit() {
    gPocket = A3D_CreateZoneSphere(0.08, 1701.1, -2499.4, 13.4);

    return 1;
}

public A3D_OnEntered(Physic:zoneid, Physic:physicid) {
    if (zoneid != gPocket) {
        return 1;
    }

    A3D_DestroyObject(physicid);

    return 1;
}
```

## См. также

- [A3D_CreateZone](A3D_CreateZone-ru): Создаёт зону в форме коробки, которая сообщает, когда в неё входят и из неё выходят подвижные физические объекты.
- [A3D_OnEntered](A3D_OnEntered-ru): Подвижный физический объект вошёл в зону.
- [A3D_OnLeft](A3D_OnLeft-ru): Подвижный физический объект вышел из зоны.
