[English](Home) | [Español](Home-es) | [Português](Home-pt-BR) | **Русский**

> [!NOTE]
> 3DAndreas — экспериментальный компонент, но уже работает на боевых серверах. Его нативы ещё могут меняться от версии к версии. Он сделан с помощью Claude Opus 5.5, модели [Anthropic](https://www.anthropic.com).

3DAndreas — компонент open.mp, который моделирует физику на карте San Andreas с помощью [Jolt Physics](https://github.com/jrouwe/JoltPhysics), отвечает на вопросы об этой карте и прокладывает по ней маршруты. Физические объекты падают, катятся, отскакивают и плавают, а игроки видят, как они движутся. Скрипты спрашивают, во что попадает луч, где земля, что пересекает фигура, где вода, что игрок видит на экране и как добраться куда угодно — по дороге или пешком.

## Демо

[![Демонстрация физики 3DAndreas на open.mp](https://img.youtube.com/vi/Szcq4VUscAc/maxresdefault.jpg)](https://youtu.be/Szcq4VUscAc)

Физические объекты, которые двигает 3DAndreas, записанные в игре на сервере open.mp. Картинка открывает видео на YouTube.

Эта вики описывает версию 0.9.0.

## Руководства

- [Установка](Installation-ru): файлы релиза, инклуд и первый запуск.
- [Настройка](Configuration-ru): параметры в `config.json` и когда их менять.
- [Физические объекты](Physics-Objects-ru): движущиеся объекты, статические объекты и зоны, что видят игроки и как идёт симуляция.
- [Настройки моделей](Model-Settings-ru): `models.json`, форма и значения, с которыми создаётся каждая модель.
- [Запросы к миру](World-Queries-ru): что видят лучи, протяжки и пересечения и что они возвращают.
- [Экран](Screen-ru): как камера игрока превращается в экран в единицах текстдравов.
- [Маршруты](Routes-ru): дороги и тропы игры, как находятся маршруты и как их показывать игрокам.
- [Навигационная сетка](Navigation-Mesh-ru): где может пройти пешеход, как построить сетку и сколько она стоит.
- [Столы с дисками](Disc-Tables-ru): удары в бильярде, шайбы и камни для кёрлинга, рассчитанные за один раз и воспроизводимые движением объектов.
- [База данных карты](Map-Database-ru): что хранит `world.db`, как его собрать и его формат.
- [Переход с ColAndreas](Coming-from-ColAndreas-ru): различия и натив, заменяющий каждую функцию.
- [Производительность](Performance-ru): сколько стоит каждый запрос и каждый вид нагрузки.

## Справочник

- [Функции](Functions-ru): все нативы, сток и колбэки по темам.
- [Флаги столкновений](Collision-Flags-ru), [Типы попаданий](Hit-Types-ru), [Поверхности](Surfaces-ru), [Части транспорта](Vehicle-Parts-ru), [Типы маршрутов](Route-Types-ru) и [Повороты](Turns-ru): константы инклуда.

## Первый скрипт

Роняет ящик перед игроком и сообщает ему, когда тот приземлится.

```pawn
#include <open.mp>
#include <3DAndreas>

public OnPlayerCommandText(playerid, cmdtext[]) {
    if (strcmp(cmdtext, "/crate", true) == 0) {
        new
            Float:x,
            Float:y,
            Float:z,
            Float:angle,
            Physic:crate
        ;

        GetPlayerPos(playerid, x, y, z);
        GetPlayerFacingAngle(playerid, angle);
        crate = A3D_CreateObject(
            1220,

            x - 2.0 * floatsin(angle, degrees),
            y + 2.0 * floatcos(angle, degrees),
            z + 2.0,

            0.0,
            0.0,
            angle,
            20.0,
            GetPlayerVirtualWorld(playerid)
        );
        A3D_SetExtra(crate, 0, playerid);

        return 1;
    }

    return 0;
}

public A3D_OnStopped(Physic:physicid, Float:x, Float:y, Float:z) {
    SendClientMessage(A3D_GetExtra(physicid, 0), -1, "Your crate landed.");

    return 1;
}
```

[`examples/playground.pwn`](https://github.com/imshooter/3DAndreas/blob/main/examples/playground.pwn) в репозитории — это filterscript с командой для каждого вида возможностей, а [`examples/gps.pwn`](https://github.com/imshooter/3DAndreas/blob/main/examples/gps.pwn) — GPS, который ведёт игрока к месту, отмеченному им на карте.
