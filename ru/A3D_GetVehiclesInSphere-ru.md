[English](A3D_GetVehiclesInSphere) | [Español](A3D_GetVehiclesInSphere-es) | [Português](A3D_GetVehiclesInSphere-pt-BR) | **Русский**

Находит транспорт в пределах расстояния от точки, начиная с ближайшего.

```pawn
native A3D_GetVehiclesInSphere(
    Float:x,
    Float:y,
    Float:z,
    Float:radius,
    vehicles[],
    size = sizeof (vehicles),
    worldid = -1,
    interiorid = -1,
    bool:sight = false
);
```

## Параметры

| Параметр | Описание | По умолчанию |
| --- | --- | --- |
| `Float:x` | Центр по оси X. |  |
| `Float:y` | Центр по оси Y. |  |
| `Float:z` | Центр по оси Z. |  |
| `Float:radius` | Расстояние от центра. |  |
| `vehicles[]` | Найденный транспорт. |  |
| `size` | Вместимость `vehicles`. | `sizeof (vehicles)` |
| `worldid` | Виртуальный мир транспорта или `-1` для любого. | `-1` |
| `interiorid` | Интерьер транспорта или `-1` для любого. | `-1` |
| `bool:sight` | Должен ли центр его видеть с учётом карты и статических объектов на пути. | `false` |

## Возвращает

- Число записанных машин.

## Примечания

Транспорт измеряется от своей позиции — центра модели. С `sight` линия от центра до этой позиции должна быть свободна от карты и статических объектов. Транспорт записывается от ближнего к дальнему.

## Пример

Механик чинит весь транспорт в радиусе десяти метров.

```pawn
stock RepairAround(playerid) {
    new
        Float:x,
        Float:y,
        Float:z,
        vehicles[32],
        count
    ;

    GetPlayerPos(playerid, x, y, z);
    count = A3D_GetVehiclesInSphere(
        x,
        y,
        z,

        10.0,
        vehicles,

        .worldid = GetPlayerVirtualWorld(playerid)
    );

    for (new i; i != count; ++i) {
        RepairVehicle(vehicles[i]);
    }
}
```

## См. также

- [A3D_GetPlayersInSphere](A3D_GetPlayersInSphere-ru): Находит игроков в пределах расстояния от точки, начиная с ближайших.
- [A3D_GetVehicleOffsetPosition](A3D_GetVehicleOffsetPosition-ru): Находит, где в мире находится точка, заданная относительно транспорта, с учётом того, как он сейчас стоит и наклонён.
- [A3D_OverlapBox](A3D_OverlapBox-ru): Находит всё, что пересекает коробка, — например, место, нужное транспорту или объекту.
