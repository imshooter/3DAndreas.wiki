[English](A3D_ApplyImpulse) | [Español](A3D_ApplyImpulse-es) | [Português](A3D_ApplyImpulse-pt-BR) | **Русский**

Толкает подвижный физический объект через его центр масс.

```pawn
native bool:A3D_ApplyImpulse(Physic:physicid, Float:x, Float:y, Float:z);
```

## Параметры

| Параметр | Описание |
| --- | --- |
| `Physic:physicid` | Физический объект, который нужно толкнуть. |
| `Float:x` | Импульс по оси X, в килограммах на метр в секунду. |
| `Float:y` | Импульс по оси Y. |
| `Float:z` | Импульс по оси Z. |

## Возвращает

- `true`, если импульс применён.
- `false`, если `physicid` — не подвижный физический объект.

## Примечания

Импульс меняет скорость на величину импульса, делённую на массу, поэтому один и тот же толчок отправляет лёгкий мяч далеко, а тяжёлый ящик едва сдвигает. Импульс `10.0` даёт мячу массой полкилограмма 20 метров в секунду, а ящику в 20 килограммов — полметра в секунду.

Толчок проходит через центр масс, поэтому не добавляет вращения. Он будит объект.

## Пример

Удар кулаком, который толкает любой объект, в который попадает.

```pawn
stock Punch(playerid, Physic:physicid) {
    new
        Float:angle
    ;

    GetPlayerFacingAngle(playerid, angle);
    A3D_ApplyImpulse(
        physicid,
        -floatsin(angle, degrees) * 40.0,
        floatcos(angle, degrees) * 40.0,
        10.0
    );
}
```

## См. также

- [A3D_SetVelocity](A3D_SetVelocity-ru): Задаёт скорость подвижного физического объекта и будит его.
- [A3D_SetAcceleration](A3D_SetAcceleration-ru): Толкает подвижный физический объект с постоянным ускорением, пока его не обнулят.
- [A3D_CreateExplosion](A3D_CreateExplosion-ru): Отталкивает подвижные физические объекты вокруг точки прочь от неё.
