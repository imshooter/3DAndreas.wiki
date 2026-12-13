[English](A3D_EulerToQuaternion) | [Español](A3D_EulerToQuaternion-es) | [Português](A3D_EulerToQuaternion-pt-BR) | **Русский**

Превращает поворот объекта в кватернион в порядке `GetVehicleRotationQuat`.

```pawn
native bool:A3D_EulerToQuaternion(
    Float:rx,
    Float:ry,
    Float:rz,
    &Float:w,
    &Float:x,
    &Float:y,
    &Float:z
);
```

## Параметры

| Параметр | Описание |
| --- | --- |
| `Float:rx` | Поворот по оси X. |
| `Float:ry` | Поворот по оси Y. |
| `Float:rz` | Поворот по оси Z. |
| `&Float:w` | Действительная часть кватерниона. |
| `&Float:x` | Часть по оси X. |
| `&Float:y` | Часть по оси Y. |
| `&Float:z` | Часть по оси Z. |

## Возвращает

- `true`, если кватернион записан.

## Примечания

Углы — те же, что у `SetObjectRot`. Кватернион — тот, который `GetVehicleRotationQuat` вернул бы для так же повёрнутого транспорта, в том же порядке: сначала `w`, затем `x`, `y` и `z`. ColAndreas пишет `w` последним, поэтому при переносе кода меняйте порядок.

## Пример

Проверяет, повёрнут ли транспорт так же, как объект, с учётом склонов.

```pawn
stock bool:IsTurnedLike(vehicleid, Float:rx, Float:ry, Float:rz) {
    new
        Float:w,
        Float:x,
        Float:y,
        Float:z,
        Float:vehicleW,
        Float:vehicleX,
        Float:vehicleY,
        Float:vehicleZ
    ;

    A3D_EulerToQuaternion(rx, ry, rz, w, x, y, z);
    GetVehicleRotationQuat(vehicleid, vehicleW, vehicleX, vehicleY, vehicleZ);

    return floatabs(w * vehicleW + x * vehicleX + y * vehicleY + z * vehicleZ) > 0.99;
}
```

## См. также

- [A3D_QuaternionToEuler](A3D_QuaternionToEuler-ru): Превращает кватернион, например из `GetVehicleRotationQuat`, в поворот объекта.
- [A3D_GetRotation](A3D_GetRotation-ru): Поворот физического объекта в виде поворота объекта.
