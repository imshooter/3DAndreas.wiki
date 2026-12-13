[English](A3D_GetStats) | [Español](A3D_GetStats-es) | [Português](A3D_GetStats-pt-BR) | **Русский**

Что компонент сделал с момента запуска сервера.

```pawn
native bool:A3D_GetStats(&active, &updates, &Float:milliseconds);
```

## Параметры

| Параметр | Описание |
| --- | --- |
| `&active` | Тела, которые бодрствуют сейчас: подвижные физические объекты, зоны, а также движущиеся игроки, транспорт и актёры. |
| `&updates` | Обновления объектов, отправленные игрокам. |
| `&Float:milliseconds` | Время, потраченное на симуляцию и отправку обновлений. |

## Возвращает

- `true`, если числа записаны.

## Примечания

`updates` считает изменения объектов, отправленные с запуска сервера: одно на каждое движение, остановку или установку объекта, сколько бы игроков его ни получили.

`milliseconds` — время на симуляцию и расчёт обновлений, без колбэков, которые вызывает компонент. Прочитайте его дважды и разделите разницу на число секунд между чтениями, чтобы получить стоимость в секунду. См. [Производительность](Performance-ru).

## Пример

Печатает, сколько компонент потратил за последнюю минуту.

```pawn
static
    gLastUpdates,
    Float:gLastMilliseconds
;

forward @Stats_Print();
public @Stats_Print() {
    new
        active,
        updates,
        Float:milliseconds
    ;

    A3D_GetStats(active, updates, milliseconds);
    printf(
        "3DAndreas: %i bodies awake, %i updates and %.1f ms in the last minute",
        active,
        updates - gLastUpdates,
        milliseconds - gLastMilliseconds
    );
    gLastUpdates = updates;
    gLastMilliseconds = milliseconds;

    return 1;
}

public OnGameModeInit() {
    SetTimer("@Stats_Print", 60000, true);

    return 1;
}
```

## См. также

- [A3D_SetSyncError](A3D_SetSyncError-ru): Задаёт, насколько видимый игрокам объект может отойти от тела, прежде чем будет отправлено новое движение.
- [A3D_IsMoving](A3D_IsMoving-ru): Бодрствует ли подвижный физический объект или находится ли статический объект или зона в пути через `A3D_MoveObject`.
