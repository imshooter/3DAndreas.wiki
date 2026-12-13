[English](A3D_PredictTrajectory) | [Español](A3D_PredictTrajectory-es) | [Português](A3D_PredictTrajectory-pt-BR) | **Русский**

Отслеживает брошенный предмет, например гранату, и находит, где он впервые приземлится.

Траектория — это кривая броска под действием `gravity`, без сопротивления воздуха. С `radius` отслеживается сфера такого размера, а точка — её центр в момент касания. Начинайте за пределами бросающего или уберите `A3D_COLLIDE_PLAYERS` из `flags`.

```pawn
native bool:A3D_PredictTrajectory(
    Float:x,
    Float:y,
    Float:z,
    Float:vx,
    Float:vy,
    Float:vz,
    &Float:hitX,
    &Float:hitY,
    &Float:hitZ,
    &Float:time = 0.0,
    &A3D_HIT:type = A3D_HIT_MAP,
    &hitid = 0,
    &material = 0,
    Float:radius = 0.0,
    Float:gravity = 9.81,
    Float:duration = 10.0,
    worldid = -1,
    A3D_COLLIDE:flags = A3D_COLLIDE_ALL,
    interiorid = -1
);
```

## Параметры

| Параметр | Описание | По умолчанию |
| --- | --- | --- |
| `Float:x` | Начало по оси X. |  |
| `Float:y` | Начало по оси Y. |  |
| `Float:z` | Начало по оси Z. |  |
| `Float:vx` | Скорость по оси X, в метрах в секунду. |  |
| `Float:vy` | Скорость по оси Y. |  |
| `Float:vz` | Скорость по оси Z. |  |
| `&Float:hitX` | Точка приземления по оси X. |  |
| `&Float:hitY` | Точка по оси Y. |  |
| `&Float:hitZ` | Точка по оси Z. |  |
| `&Float:time` | Сколько секунд длится полёт. | `0.0` |
| `&A3D_HIT:type` | На что он приземлится. | `A3D_HIT_MAP` |
| `&hitid` | Модель объекта карты или физический объект, статический объект, игрок, транспорт или актёр. | `0` |
| `&material` | Поверхность игры, на которую он приземлится. | `0` |
| `Float:radius` | Радиус брошенного или `0.0` для точки. | `0.0` |
| `Float:gravity` | Гравитация в метрах в секунду за секунду. | `9.81` |
| `Float:duration` | Самый долгий отслеживаемый полёт в секундах. | `10.0` |
| `worldid` | Виртуальный мир для поиска или `-1` для всех миров. | `-1` |
| `A3D_COLLIDE:flags` | На что он может приземлиться. | `A3D_COLLIDE_ALL` |
| `interiorid` | Интерьер, к которому относится поиск, или `-1` для всех интерьеров. | `-1` |

## Возвращает

- `true`, если он приземляется в пределах `duration`.
- `false`, если он летит дальше или падает ниже `3dandreas.floor`.

## Как это работает

Полёт режется на шаги по 1/30 секунды. Каждый шаг идёт по прямой между двумя точками кривой — лучом или, с `radius`, протяжкой сферы. При гравитации игры шаг отклоняется от кривой меньше чем на два миллиметра, поэтому точка приземления лежит на кривой. `time` измеряется вдоль шага, на котором предмет приземлился.

У броска нет сопротивления воздуха и отскока. Первое касание — это приземление. Поиск заканчивается на `duration` или когда траектория опускается ниже `3dandreas.floor`.

Бросок, который приземляется в 60 метрах, стоит около 60 микросекунд.

## Заметки

- Начинайте бросок за пределами бросающего или уберите `A3D_COLLIDE_PLAYERS` из флагов, иначе он сразу приземлится на самого бросающего.
- С `A3D_COLLIDE_WATER` во флагах бросок приземляется на воду. Без него — на дно.
- Результат совпадает с физическим объектом, брошенным так же, только до первого касания: после него объект отскакивает и катится.

## Пример

Отмечает, куда упала бы граната, брошенная туда, куда смотрит камера.

```pawn
stock MarkGrenade(playerid) {
    new
        Float:x,
        Float:y,
        Float:z,
        Float:frontX,
        Float:frontY,
        Float:frontZ,
        Float:hitX,
        Float:hitY,
        Float:hitZ,
        Float:time,
        A3D_HIT:type,
        hitid,
        material
    ;

    GetPlayerPos(playerid, x, y, z);
    GetPlayerCameraFrontVector(playerid, frontX, frontY, frontZ);

    if (!A3D_PredictTrajectory(
        x,
        y,
        z + 0.7,

        frontX * 15.0,
        frontY * 15.0,
        frontZ * 15.0 + 4.0,

        hitX,
        hitY,
        hitZ,

        time,
        type,
        hitid,
        material,
        0.1,

        .worldid = GetPlayerVirtualWorld(playerid),
        .flags = A3D_COLLIDE_ALL & ~A3D_COLLIDE_PLAYERS
    )) {
        return;
    }

    SetPlayerCheckpoint(playerid, hitX, hitY, hitZ, 1.0);
}
```

## См. также

- [A3D_SweepSphere](A3D_SweepSphere-ru): Протягивает сферу вдоль отрезка и находит, где она впервые чего-то коснётся.
- [A3D_RayCast](A3D_RayCast-ru): Находит первое, во что попадает отрезок между двумя точками.
- [A3D_SetGravity](A3D_SetGravity-ru): Задаёт, насколько сильно падает подвижный физический объект.
