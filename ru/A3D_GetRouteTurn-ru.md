[English](A3D_GetRouteTurn) | [Español](A3D_GetRouteTurn-es) | [Português](A3D_GetRouteTurn-pt-BR) | **Русский**

Читает поворот маршрута на перекрёстке, где сходится больше двух путей.

Повороты в нескольких метрах друг от друга считаются одним, поэтому пересечение разделённой дороги — это один поворот. Маршрут, который начинается против `heading`, начинается с `A3D_TURN_BACK` в первой точке.

```pawn
native A3D_TURN:A3D_GetRouteTurn(
    Route:routeid,
    index,
    &Float:x,
    &Float:y,
    &Float:z,
    &Float:distance = 0.0
);
```

## Параметры

| Параметр | Описание | По умолчанию |
| --- | --- | --- |
| `Route:routeid` | Маршрут, который нужно прочитать. |  |
| `index` | Номер поворота, начиная с `0`. |  |
| `&Float:x` | Перекрёсток по оси X. |  |
| `&Float:y` | Перекрёсток по оси Y. |  |
| `&Float:z` | Перекрёсток по оси Z. |  |
| `&Float:distance` | Расстояние от начала маршрута до перекрёстка, в метрах. | `0.0` |

## Возвращает

- Поворот.
- `A3D_TURN_NONE`, если нет маршрута или поворота.

## Примечания

Угол поворота измеряется между направлениями дорог за несколько метров до и после перекрёстка. Что означает каждое значение, объясняет страница [Повороты](Turns-ru). Повороты ближе 25 метров друг к другу считаются одним, поэтому пересечение разделённой дороги — это один поворот налево, а не два.

## Пример

Пишет поворот так, как его читает водитель.

```pawn
static const gTurnText[A3D_TURN][] = {
    "Continue",
    "Keep left",
    "Turn left",
    "Turn sharp left",
    "Keep right",
    "Turn right",
    "Turn sharp right",
    "Turn back"
};

stock DescribeTurn(Route:routeid, index, text[], size = sizeof (text)) {
    new
        Float:x,
        Float:y,
        Float:z,
        Float:distance,
        A3D_TURN:turn = A3D_GetRouteTurn(routeid, index, x, y, z, distance)
    ;

    format(text, size, "%s after %.0f metres", gTurnText[turn], distance);
}
```

## См. также

- [A3D_GetRouteTurnCount](A3D_GetRouteTurnCount-ru): Число поворотов маршрута.
- [A3D_GetRouteProgress](A3D_GetRouteProgress-ru): Находит, где точка находится на маршруте: сколько осталось, как далеко она от маршрута и какой следующий поворот.
