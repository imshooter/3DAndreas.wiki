[English](A3D_CreateArea) | [Español](A3D_CreateArea-es) | [Português](A3D_CreateArea-pt-BR) | **Русский**

Создаёт четыре стены вокруг прямоугольника на земле.

```pawn
stock bool:A3D_CreateArea(
    Float:minX,
    Float:minY,
    Float:maxX,
    Float:maxY,
    Float:minZ,
    Float:maxZ,
    Physic:walls[4],
    worldid = -1,
    Float:width = 0.2,
    interiorid = -1
)
```

## Параметры

| Параметр | Описание | По умолчанию |
| --- | --- | --- |
| `Float:minX` | Западный край. |  |
| `Float:minY` | Южный край. |  |
| `Float:maxX` | Восточный край. |  |
| `Float:maxY` | Северный край. |  |
| `Float:minZ` | Низ стен. |  |
| `Float:maxZ` | Верх стен. |  |
| `Physic:walls[4]` | Четыре созданные стены: южная, северная, западная и восточная. |  |
| `worldid` | Виртуальный мир, в котором они сталкиваются, или `-1` для всех миров. | `-1` |
| `Float:width` | Толщина каждой стены снаружи прямоугольника. | `0.2` |
| `interiorid` | Интерьер, в котором они сталкиваются, или `-1` для всех интерьеров. | `-1` |

## Возвращает

- `true`, если созданы все четыре стены.
- `false`, если прямоугольник пустой или мир заполнен.

## Примечания

Сток инклуда, который создаёт четыре статические коробки через [A3D_CreateStaticBox](A3D_CreateStaticBox-ru). Стены стоят снаружи прямоугольника, поэтому весь прямоугольник внутри остаётся свободным. Южная и северная стены выступают за углы на `width` и закрывают углы.

Если стену создать не удалось, уже созданные стены удаляются, а функция возвращает `false`. Каждая стена — отдельный статический объект, который удаляется через [A3D_DestroyObject](A3D_DestroyObject-ru).

## Пример

Удерживает мячи игры внутри поля.

```pawn
static
    Physic:gPitch[4]
;

public OnGameModeInit() {
    if (!A3D_CreateArea(1680.0, -2520.0, 1720.0, -2480.0, 12.5, 15.5, gPitch)) {
        print("The pitch could not be walled.");
    }

    return 1;
}

public OnGameModeExit() {
    for (new i; i != sizeof (gPitch); ++i) {
        A3D_DestroyObject(gPitch[i]);
    }

    return 1;
}
```

## См. также

- [A3D_CreateStaticBox](A3D_CreateStaticBox-ru): Создаёт невидимую коробку, которая никогда не движется, — например, стену или пол.
- [A3D_DestroyObject](A3D_DestroyObject-ru): Удаляет физический объект, статический объект или зону, а также глобальный объект, который его показывает.
