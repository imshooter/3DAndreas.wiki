[English](A3D_GetModelPhysics) | [Español](A3D_GetModelPhysics-es) | [Português](A3D_GetModelPhysics-pt-BR) | **Русский**

Находит, как игра двигает модель, которую можно сбить, — например, урну или ящик, — в тех значениях, которые принимают нативы этого инклуда.

Значения берутся из object.dat. Плавучесть — это `100.0`, делённое на долю объекта, которую игра держит под водой, а затухание соответствует сопротивлению воздуха игры при 50 кадрах в секунду.

```pawn
native bool:A3D_GetModelPhysics(
    modelid,
    &Float:mass,
    &Float:bounce,
    &Float:buoyancy,
    &Float:damping
);
```

## Параметры

| Параметр | Описание |
| --- | --- |
| `modelid` | Модель, которую нужно прочитать. |
| `&Float:mass` | Масса в килограммах, для `A3D_CreateObject`. |
| `&Float:bounce` | Упругость, для `A3D_SetBounce`. |
| `&Float:buoyancy` | Плавучесть, для `A3D_SetBuoyancy`. |
| `&Float:damping` | Потеря скорости, для значения `linear` в `A3D_SetDamping`. |

## Возвращает

- `true`, если значения записаны.
- `false`, если игра никогда не двигает эту модель или в базе нет таких данных.

## Примечания

Эти данные есть только у 826 моделей из `object.dat` — урн, ящиков, конусов, бочек и других объектов, которые игра позволяет сбивать. Значения пересчитываются в то, что принимают нативы инклуда:

| Значение | Из `object.dat` |
| --- | --- |
| `mass` | Масса без изменений. |
| `bounce` | Упругость без изменений. |
| `buoyancy` | `100.0`, делённое на долю объекта, которую игра держит под водой. |
| `damping` | Сопротивление воздуха, пересчитанное в потерю скорости за секунду при 50 кадрах в секунду игры. |

Некоторые значения игры странные. Пляжный мяч весит 1000 килограммов, а несколько объектов, которые никогда не должны двигаться, — 99 999. Проверяйте массу перед использованием.

## Пример

Создаёт объект, который движется так же, как его двигает игра.

```pawn
stock Physic:CreateGameObject(modelid, Float:x, Float:y, Float:z) {
    new
        Float:mass,
        Float:bounce,
        Float:buoyancy,
        Float:damping,
        Physic:physicid
    ;

    if (!A3D_GetModelPhysics(modelid, mass, bounce, buoyancy, damping)) {
        return A3D_CreateObject(modelid, x, y, z);
    }

    physicid = A3D_CreateObject(modelid, x, y, z, 0.0, 0.0, 0.0, mass);
    A3D_SetBounce(physicid, bounce);
    A3D_SetBuoyancy(physicid, buoyancy);
    A3D_SetDamping(physicid, damping, 0.3);

    return physicid;
}
```

## См. также

- [A3D_CreateObject](A3D_CreateObject-ru): Создаёт подвижный физический объект в форме коллизии модели или такой, как модель описана в `models.json`.
- [A3D_SetBounce](A3D_SetBounce-ru): Задаёт, насколько сильно отскакивает физический объект.
- [A3D_SetBuoyancy](A3D_SetBuoyancy-ru): Заставляет подвижный физический объект плавать в воде карты.
- [A3D_SetDamping](A3D_SetDamping-ru): Задаёт, как быстро подвижный физический объект сам теряет скорость и вращение.
