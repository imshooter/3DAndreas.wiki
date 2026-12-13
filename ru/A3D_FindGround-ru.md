[English](A3D_FindGround) | [Español](A3D_FindGround-es) | [Português](A3D_FindGround-pt-BR) | **Русский**

Находит землю под точкой.

Смотрит вниз от точки, поэтому под мостом или внутри здания находит пол внизу, а не крышу сверху.

```pawn
native bool:A3D_FindGround(
    Float:x,
    Float:y,
    Float:z,
    &Float:groundZ,
    worldid = -1,
    A3D_COLLIDE:flags = A3D_COLLIDE_MAP | A3D_COLLIDE_STATIC,
    Float:depth = 1000.0,
    interiorid = -1
);
```

## Параметры

| Параметр | Описание | По умолчанию |
| --- | --- | --- |
| `Float:x` | Точка по оси X. |  |
| `Float:y` | Точка по оси Y. |  |
| `Float:z` | Точка по оси Z, откуда начинается поиск. |  |
| `&Float:groundZ` | Высота земли. |  |
| `worldid` | Виртуальный мир для поиска или `-1` для всех миров. | `-1` |
| `A3D_COLLIDE:flags` | Что считается землёй; по умолчанию карта и статические объекты. | `A3D_COLLIDE_MAP | A3D_COLLIDE_STATIC` |
| `Float:depth` | Насколько глубоко искать. | `1000.0` |
| `interiorid` | Интерьер, к которому относится поиск, или `-1` для всех интерьеров. | `-1` |

## Возвращает

- `true`, если земля найдена.
- `false`, если в пределах `depth` внизу ничего нет.

## Примечания

Поиск идёт строго вниз от точки, поэтому начинайте его чуть выше ожидаемой земли — например, с позиции игрока. Поиск с высоты в небе раньше земли найдёт крыши, мосты и интерьеры, которые игра размещает в небе.

Начиная с 0.8.6 карта читается из столбцов, которые поток заполняет после запуска сервера, — примерно за микросекунду и так же точно, как луч. Статические тела и остальные виды из `flags` по-прежнему берутся из физического мира, а пока столбцы не заполнены, поиск идёт лучом.

`CA_FindZ_For2DCoord` из ColAndreas ищет с высоты `700.0` до `-1000.0`. Тот же поиск здесь — точка на `700.0` с `depth`, равным `1700.0`, и флагом `A3D_COLLIDE_MAP`.

## Пример

Кладёт объект на пол под игроком, опирая его на самую нижнюю точку.

```pawn
stock DropModel(playerid, modelid) {
    new
        Float:x,
        Float:y,
        Float:z,
        Float:groundZ,
        Float:minX,
        Float:minY,
        Float:minZ,
        Float:maxX,
        Float:maxY,
        Float:maxZ
    ;

    GetPlayerPos(playerid, x, y, z);

    if (!A3D_FindGround(x, y, z, groundZ, GetPlayerVirtualWorld(playerid))) {
        return INVALID_OBJECT_ID;
    }

    A3D_GetModelBoundingBox(modelid, minX, minY, minZ, maxX, maxY, maxZ);

    return CreateObject(modelid, x, y, groundZ - minZ, 0.0, 0.0, 0.0);
}
```

## См. также

- [A3D_RayCast](A3D_RayCast-ru): Находит первое, во что попадает отрезок между двумя точками.
- [A3D_FindRandomPoint](A3D_FindRandomPoint-ru): Находит случайное место на земле вокруг точки, где что-то поместится, — например, точку спавна или упавший предмет.
- [A3D_GetModelBoundingBox](A3D_GetModelBoundingBox-ru): Находит коробку, в которую помещается модель, вокруг её позиции.
