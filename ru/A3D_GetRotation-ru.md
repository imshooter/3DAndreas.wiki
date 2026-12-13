[English](A3D_GetRotation) | [Español](A3D_GetRotation-es) | [Português](A3D_GetRotation-pt-BR) | **Русский**

Поворот физического объекта в виде поворота объекта.

```pawn
native bool:A3D_GetRotation(Physic:physicid, &Float:rx, &Float:ry, &Float:rz);
```

## Параметры

| Параметр | Описание |
| --- | --- |
| `Physic:physicid` | Физический объект, который нужно прочитать. |
| `&Float:rx` | Поворот по оси X. |
| `&Float:ry` | Поворот по оси Y. |
| `&Float:rz` | Поворот по оси Z. |

## Возвращает

- `true`, если поворот записан.
- `false`, если `physicid` — не физический объект.

## Примечания

Углы могут отличаться от переданных в [A3D_SetRotation](A3D_SetRotation-ru) и всё равно описывать тот же поворот: несколько наборов углов поворачивают объект одинаково.

## Пример

Проверяет, упал ли ящик на бок.

```pawn
stock bool:HasTippedOver(Physic:crate) {
    new
        Float:rx,
        Float:ry,
        Float:rz
    ;

    if (!A3D_GetRotation(crate, rx, ry, rz)) {
        return false;
    }

    return floatcos(rx, degrees) * floatcos(ry, degrees) < 0.5;
}
```

## См. также

- [A3D_SetRotation](A3D_SetRotation-ru): Сразу поворачивает физический объект в новое положение.
- [A3D_EulerToQuaternion](A3D_EulerToQuaternion-ru): Превращает поворот объекта в кватернион в порядке `GetVehicleRotationQuat`.
