[English](A3D_GetObjectID) | [Español](A3D_GetObjectID-es) | [Português](A3D_GetObjectID-pt-BR) | **Русский**

Глобальный объект, который показывает физический объект.

```pawn
native A3D_GetObjectID(Physic:physicid);
```

## Параметры

| Параметр | Описание |
| --- | --- |
| `Physic:physicid` | Физический объект, который нужно прочитать. |

## Возвращает

- Объект.
- `INVALID_OBJECT_ID`, если объекта нет или `physicid` — не физический объект.

## Примечания

Глобальный объект есть только у подвижного объекта, созданного с моделью. Статические объекты, зоны, объекты с моделью `-1` и объекты, переданные объекту стримера, возвращают `INVALID_OBJECT_ID`.

Объект двигает компонент. Менять его материал, текст или столкновение с камерой безопасно, а двигать — нет: следующее обновление вернёт его на место.

## Пример

Не даёт камере натыкаться на мячи.

```pawn
stock Physic:CreateBall(Float:x, Float:y, Float:z) {
    new const
        Physic:ball = A3D_CreateSphere(1598, 0.3, x, y, z, 0.5)
    ;

    SetObjectNoCameraCol(A3D_GetObjectID(ball));

    return ball;
}
```

## См. также

- [A3D_AttachDynamicObject](A3D_AttachDynamicObject-ru): Показывает подвижный физический объект через объект стримера вместо глобального объекта.
- [A3D_CreateObject](A3D_CreateObject-ru): Создаёт подвижный физический объект в форме коллизии модели или такой, как модель описана в `models.json`.
