[English](A3D_GetWaterLevel) | [Español](A3D_GetWaterLevel-es) | [Português](A3D_GetWaterLevel-pt-BR) | **Русский**

Находит высоту воды в точке карты.

Если точку покрывают два водоёма, учитывается более высокий. За краями карты лежит море на высоте `0.0`, как в игре. Уровень — это уровень спокойной воды, без волн.

```pawn
native bool:A3D_GetWaterLevel(Float:x, Float:y, &Float:level);
```

## Параметры

| Параметр | Описание |
| --- | --- |
| `Float:x` | Точка по оси X. |
| `Float:y` | Точка по оси Y. |
| `&Float:level` | Высота поверхности воды. |

## Возвращает

- `true`, если вода покрывает точку.
- `false`, если вода её не покрывает или в базе нет воды.

## Примечания

Вода — это 307 полигонов `water.dat` в [базе данных карты](Map-Database-ru). Уровень не учитывает то, что находится над точкой, поэтому точка под крышей или внутри здания рядом с бассейном всё равно получает уровень бассейна. Проверить, что точка действительно в воде, помогает [A3D_IsPointInWater](A3D_IsPointInWater-ru).

Вызов стоит около 0,2 микросекунды.

## Пример

Ставит лодку на воду там, где игрок стоит на пирсе.

```pawn
stock SpawnBoatHere(playerid) {
    new
        Float:x,
        Float:y,
        Float:z,
        Float:level
    ;

    GetPlayerPos(playerid, x, y, z);

    if (!A3D_GetWaterLevel(x, y, level)) {
        return INVALID_VEHICLE_ID;
    }

    return CreateVehicle(473, x, y, level + 0.5, 0.0, -1, -1, 60);
}
```

## См. также

- [A3D_IsPointInWater](A3D_IsPointInWater-ru): Находится ли точка в воде карты.
- [A3D_SetBuoyancy](A3D_SetBuoyancy-ru): Заставляет подвижный физический объект плавать в воде карты.
