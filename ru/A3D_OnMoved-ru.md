[English](A3D_OnMoved) | [Español](A3D_OnMoved-es) | [Português](A3D_OnMoved-pt-BR) | **Русский**

Статический объект или зона дошли до конца движения, которое им задал `A3D_MoveObject`.

```pawn
public A3D_OnMoved(Physic:physicid)
```

## Параметры

| Параметр | Описание |
| --- | --- |
| `Physic:physicid` | Статический объект или зона, которые прибыли. |

## Примечания

Тело стоит точно там, где заканчивается движение, со своим поворотом. Движение, прерванное [A3D_StopObject](A3D_StopObject-ru), [A3D_SetPosition](A3D_SetPosition-ru) или [A3D_SetRotation](A3D_SetRotation-ru), его не вызывает.

Вызывается в скрипте, создавшем тело.

## Пример

Отправляет лифт обратно вниз, как только он поднялся на крышу.

```pawn
new
    gLift,
    Physic:gLiftBody,
    Float:gLiftX,
    Float:gLiftY,
    Float:gLiftZ
;

public A3D_OnMoved(Physic:physicid) {
    if (physicid == gLiftBody) {
        MoveObject(gLift, gLiftX, gLiftY, gLiftZ, 2.0);
        A3D_MoveObject(gLiftBody, gLiftX, gLiftY, gLiftZ, 2.0);
    }

    return 1;
}
```

## См. также

- [A3D_MoveObject](A3D_MoveObject-ru): Двигает статический объект или зону по прямой с заданной скоростью, как `MoveObject` двигает объект, и по пути поворачивает его, чтобы он пришёл с нужным поворотом.
- [A3D_StopObject](A3D_StopObject-ru): Прерывает там, где он сейчас, движение, которое `A3D_MoveObject` задал статическому объекту или зоне.
