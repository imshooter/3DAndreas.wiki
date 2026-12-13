[English](A3D_SweepModel) | [Español](A3D_SweepModel-es) | [Português](A3D_SweepModel-pt-BR) | **Русский**

Протягивает модель — такую, какой её рисует игра, — вдоль отрезка и находит, где она впервые чего-то коснётся: например, предмет, опускаемый, пока не ляжет на стол или землю.

```pawn
native bool:A3D_SweepModel(
    modelid,
    Float:startX,
    Float:startY,
    Float:startZ,
    Float:endX,
    Float:endY,
    Float:endZ,
    Float:rx,
    Float:ry,
    Float:rz,
    &Float:x,
    &Float:y,
    &Float:z,
    &A3D_HIT:type = A3D_HIT_MAP,
    &hitid = 0,
    &material = 0,
    worldid = -1,
    A3D_COLLIDE:flags = A3D_COLLIDE_ALL,
    interiorid = -1
);
```

## Параметры

| Параметр | Описание | По умолчанию |
| --- | --- | --- |
| `modelid` | Модель, которую нужно протянуть, включая пользовательские. |  |
| `Float:startX` | Начало её позиции по оси X. |  |
| `Float:startY` | Начало по оси Y. |  |
| `Float:startZ` | Начало по оси Z. |  |
| `Float:endX` | Конец её позиции по оси X. |  |
| `Float:endY` | Конец по оси Y. |  |
| `Float:endZ` | Конец по оси Z. |  |
| `Float:rx` | Поворот модели по оси X. |  |
| `Float:ry` | Поворот модели по оси Y. |  |
| `Float:rz` | Поворот модели по оси Z. |  |
| `&Float:x` | Позиция, где она остановилась, по оси X, или конец, если она ничего не коснулась. |  |
| `&Float:y` | Позиция по оси Y. |  |
| `&Float:z` | Позиция по оси Z. |  |
| `&A3D_HIT:type` | Чего она коснулась. | `A3D_HIT_MAP` |
| `&hitid` | Модель объекта карты или физический объект, статический объект, игрок, транспорт или актёр, которого она коснулась. | `0` |
| `&material` | Поверхность игры, которой она коснулась; см. `A3D_GetMaterialName`. | `0` |
| `worldid` | Виртуальный мир для поиска или `-1` для всех миров. | `-1` |
| `A3D_COLLIDE:flags` | Чего может касаться модель. | `A3D_COLLIDE_ALL` |
| `interiorid` | Интерьер, к которому относится поиск, или `-1` для всех интерьеров. | `-1` |

## Возвращает

- `true`, если модель чего-то коснулась.
- `false`, если она дошла до конца, база не знает, как рисуется модель, или поворот не конечен.

## Примечания

Модель — это выпуклая оболочка того, что рисует её файл .dff, повёрнутая на заданный угол, как её читает [A3D_GetModelVisualBox](A3D_GetModelVisualBox-ru). [A3D_SweepSphere](A3D_SweepSphere-ru) двигает шар, а этот натив — форму, которую видит игрок, поэтому предмет останавливается своим углом у стены и ложится на край стола, если свисает с него. Если она ничего не коснулась, записывается конец отрезка, а натив возвращает `false`, так что точкой можно пользоваться всегда. Воды она не касается.

Модель, которая начинает внутри чего-то, останавливается там, где начала. То, чего она только касается, не находясь у неё на пути, — например, стена, вдоль которой она опускается, или пол, от которого поднимается, — её не останавливает. Поэтому за протяжкой вперёд, закончившейся у стены, может следовать протяжка вниз вдоль неё.

Две протяжки кладут предмет перед игроком. Первая, вперёд из рук, останавливает его перед стенами и столами высотой с руки. Вторая, вниз, кладёт его на то, что лежит под всей его формой. Каждая занимает от 0,5 до 5,5 микросекунды; больше всего — в центре Лос-Сантоса, где карта плотнее всего.

## Пример

Кладёт оружие перед игроком: сначала вперёд из рук, потом вниз.

```pawn
#define GUN_MODEL                       (355)
#define DROP_DISTANCE                   (0.85)
#define HAND_HEIGHT                     (0.2)
#define DROP_DEPTH                      (3.0)

stock PutGunDown(playerid) {
    new
        Float:x,
        Float:y,
        Float:z,
        Float:angle,
        Float:rx,
        Float:ry,
        Float:rz
    ;

    GetPlayerPos(playerid, x, y, z);
    GetPlayerFacingAngle(playerid, angle);

    if (!A3D_GetModelRestRotation(GUN_MODEL, 90.0, 0.0, angle, rx, ry, rz)) {
        return INVALID_OBJECT_ID;
    }

    new const
        Float:handZ = z + HAND_HEIGHT,
        Float:frontX = x + DROP_DISTANCE * floatsin(-angle, degrees),
        Float:frontY = y + DROP_DISTANCE * floatcos(-angle, degrees)
    ;

    new
        Float:reachX,
        Float:reachY,
        Float:reachZ,
        Float:restX,
        Float:restY,
        Float:restZ
    ;

    A3D_SweepModel(
        GUN_MODEL, x, y, handZ,
        frontX, frontY, handZ,
        rx, ry, rz,
        reachX, reachY, reachZ,
        .flags = A3D_COLLIDE_MAP | A3D_COLLIDE_STATIC
    );

    new const bool:rests = A3D_SweepModel(
        GUN_MODEL, reachX, reachY, handZ,
        reachX, reachY, handZ - DROP_DEPTH,
        rx, ry, rz,
        restX, restY, restZ,
        .flags = A3D_COLLIDE_MAP | A3D_COLLIDE_STATIC
    );

    if (!rests) {
        return INVALID_OBJECT_ID;
    }

    return CreateObject(GUN_MODEL, restX, restY, restZ, rx, ry, rz);
}
```

## См. также

- [A3D_SweepSphere](A3D_SweepSphere-ru): Протягивает сферу вдоль отрезка и находит, где она впервые чего-то коснётся.
- [A3D_GetModelRestRotation](A3D_GetModelRestRotation-ru): Находит, как модель — такой, какой её рисует игра, — ляжет на ровную землю, если положить её туда с заданным поворотом: например, оружие, положенное на бок, ляжет вдоль.
- [A3D_GetModelVisualBox](A3D_GetModelVisualBox-ru): Находит коробку, в которую помещается модель такой, какой её рисует игра, вокруг её позиции.
