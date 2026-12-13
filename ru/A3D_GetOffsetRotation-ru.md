[English](A3D_GetOffsetRotation) | [Español](A3D_GetOffsetRotation-es) | [Português](A3D_GetOffsetRotation-pt-BR) | **Русский**

Находит поворот в мире того, что повёрнуто относительно объекта, — например, объекта, прикреплённого к другому.

```pawn
native bool:A3D_GetOffsetRotation(
    Float:rx,
    Float:ry,
    Float:rz,
    Float:offsetRX,
    Float:offsetRY,
    Float:offsetRZ,
    &Float:worldRX,
    &Float:worldRY,
    &Float:worldRZ
);
```

## Параметры

| Параметр | Описание |
| --- | --- |
| `Float:rx` | Поворот объекта по оси X. |
| `Float:ry` | Поворот по оси Y. |
| `Float:rz` | Поворот по оси Z. |
| `Float:offsetRX` | Поворот относительно объекта по оси X. |
| `Float:offsetRY` | Относительный поворот по оси Y. |
| `Float:offsetRZ` | Относительный поворот по оси Z. |
| `&Float:worldRX` | Поворот в мире по оси X. |
| `&Float:worldRY` | Поворот по оси Y. |
| `&Float:worldRZ` | Поворот по оси Z. |

## Возвращает

- `true`, если поворот записан.

## Примечания

Относительный поворот применяется в системе координат объекта — так прикреплённый объект поворачивается вместе с тем, к чему прикреплён. Вместе с [A3D_GetOffsetPosition](A3D_GetOffsetPosition-ru) он ставит один объект на другой без прикрепления.

## Пример

Ставит ящик на другой с поворотом на четверть оборота, как бы ни был повёрнут нижний ящик.

```pawn
stock StackCrate(Float:x, Float:y, Float:z, Float:rx, Float:ry, Float:rz) {
    new
        Float:topX,
        Float:topY,
        Float:topZ,
        Float:topRX,
        Float:topRY,
        Float:topRZ
    ;

    A3D_GetOffsetPosition(x, y, z, rx, ry, rz, 0.0, 0.0, 0.7, topX, topY, topZ);
    A3D_GetOffsetRotation(rx, ry, rz, 0.0, 0.0, 90.0, topRX, topRY, topRZ);

    return CreateObject(1271, topX, topY, topZ, topRX, topRY, topRZ);
}
```

## См. также

- [A3D_GetOffsetPosition](A3D_GetOffsetPosition-ru): Находит, где в мире находится точка, заданная относительно объекта, — например, место на столе или конец пандуса.
- [A3D_GetLookRotation](A3D_GetLookRotation-ru): Находит поворот, который разворачивает перед объекта, его ось Y, к точке, — например, для камеры или турели.
