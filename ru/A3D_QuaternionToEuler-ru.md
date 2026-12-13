[English](A3D_QuaternionToEuler) | [Español](A3D_QuaternionToEuler-es) | [Português](A3D_QuaternionToEuler-pt-BR) | **Русский**

Превращает кватернион, например из `GetVehicleRotationQuat`, в поворот объекта.

```pawn
native bool:A3D_QuaternionToEuler(
    Float:w,
    Float:x,
    Float:y,
    Float:z,
    &Float:rx,
    &Float:ry,
    &Float:rz
);
```

## Параметры

| Параметр | Описание |
| --- | --- |
| `Float:w` | Действительная часть кватерниона. |
| `Float:x` | Часть по оси X. |
| `Float:y` | Часть по оси Y. |
| `Float:z` | Часть по оси Z. |
| `&Float:rx` | Поворот по оси X. |
| `&Float:ry` | Поворот по оси Y. |
| `&Float:rz` | Поворот по оси Z. |

## Возвращает

- `true`, если поворот записан.

## Примечания

Обратное к [A3D_EulerToQuaternion](A3D_EulerToQuaternion-ru). Превращает поворот транспорта в поворот объекта по всем осям, тогда как угол поворота транспорта даёт только курс.

## Пример

Оставляет обломки повёрнутыми точно так же, как был транспорт, в том числе на склоне.

```pawn
stock LeaveWreck(vehicleid) {
    new
        Float:x,
        Float:y,
        Float:z,
        Float:w,
        Float:qx,
        Float:qy,
        Float:qz,
        Float:rx,
        Float:ry,
        Float:rz
    ;

    GetVehiclePos(vehicleid, x, y, z);
    GetVehicleRotationQuat(vehicleid, w, qx, qy, qz);
    A3D_QuaternionToEuler(w, qx, qy, qz, rx, ry, rz);

    return CreateObject(3593, x, y, z, rx, ry, rz);
}
```

## См. также

- [A3D_EulerToQuaternion](A3D_EulerToQuaternion-ru): Превращает поворот объекта в кватернион в порядке `GetVehicleRotationQuat`.
- [A3D_GetVehicleOffsetPosition](A3D_GetVehicleOffsetPosition-ru): Находит, где в мире находится точка, заданная относительно транспорта, с учётом того, как он сейчас стоит и наклонён.
