[English](A3D_GetVehiclesOnScreen) | [Español](A3D_GetVehiclesOnScreen-es) | [Português](A3D_GetVehiclesOnScreen-pt-BR) | **Русский**

Находит транспорт на экране игрока в том же виртуальном мире и интерьере, начиная с ближайшего, кроме того, в котором он сидит.

```pawn
native A3D_GetVehiclesOnScreen(
    playerid,
    vehicles[],
    size = sizeof (vehicles),
    bool:sight = false,
    Float:range = 300.0
);
```

## Параметры

| Параметр | Описание | По умолчанию |
| --- | --- | --- |
| `playerid` | Игрок, чей это экран. |  |
| `vehicles[]` | Найденный транспорт. |  |
| `size` | Вместимость `vehicles`. | `sizeof (vehicles)` |
| `bool:sight` | Должна ли камера его видеть с учётом карты и статических объектов на пути. | `false` |
| `Float:range` | Как далеко от камеры искать. | `300.0` |

## Возвращает

- Число записанных машин.

## Примечания

Транспорт виден, когда его центр находится на экране в пределах `range` от камеры, в том же виртуальном мире и интерьере. Транспорт, в котором сидит смотрящий, исключается. С `sight` также исключается транспорт, закрытый картой или статическим объектом.

## Пример

```pawn
stock CountVehiclesInView(playerid) {
    new
        vehicles[64]
    ;

    return A3D_GetVehiclesOnScreen(playerid, vehicles, .sight = true, .range = 100.0);
}
```

## См. также

- [A3D_GetPlayersOnScreen](A3D_GetPlayersOnScreen-ru): Находит игроков на экране игрока в том же виртуальном мире и интерьере, начиная с ближайших.
- [A3D_GetActorsOnScreen](A3D_GetActorsOnScreen-ru): Находит актёров на экране игрока в том же виртуальном мире, начиная с ближайших.
- [A3D_GetVehiclesInSphere](A3D_GetVehiclesInSphere-ru): Находит транспорт в пределах расстояния от точки, начиная с ближайшего.
