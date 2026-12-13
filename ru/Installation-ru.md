[English](Installation) | [Español](Installation-es) | [Português](Installation-pt-BR) | **Русский**

## Требования

- Сервер open.mp для Windows или Linux. 3DAndreas проверен с open.mp 1.6.7 на Windows, Ubuntu 20.04, Debian 12 и Ubuntu 24.04. Сборке для Linux нужна glibc 2.27 или новее.
- Никаких плагинов. Плагин streamer нужен, только чтобы показывать физические объекты через объекты стримера.

## Файлы

Скачайте последний релиз из [Releases](https://github.com/imshooter/3DAndreas/releases) и распакуйте его в папку сервера:

| Файл | Назначение |
| --- | --- |
| `components/3DAndreas.dll` или `components/3DAndreas.so` | Сам компонент, для Windows или Linux. open.mp загружает все компоненты из этой папки. |
| `qawno/include/3DAndreas.inc` | Инклуд для скриптов. |
| `scriptfiles/3dandreas/world.db` | [База данных карты](Map-Database-ru). |
| `scriptfiles/3dandreas/models.json` | [Настройки моделей](Model-Settings-ru): формы и значения для 203 моделей. |
| `scriptfiles/3dandreas/navmesh.db` | [Навигационная сетка](Navigation-Mesh-ru), необязательная: где может пройти пешеход. Без неё вы сэкономите около 65 МБ памяти. |
| `LICENSE.txt`, `LICENSE-Jolt.txt`, `LICENSE-Recast.txt` | Лицензии 3DAndreas, Jolt Physics, а также Recast и Detour. |

## Инклуд

```pawn
#include <open.mp>
#include <streamer>
#include <3DAndreas>
```

`streamer` необязателен. Если скрипт подключает его до `3DAndreas`, инклуд добавляет public, который двигает объекты стримера для [A3D_AttachDynamicObject](A3D_AttachDynamicObject-ru).

## Первый запуск

При запуске сервера компонент читает базу данных и строит карту, затем читает настройки моделей и выводит две строки. Маршруты и навигационная сетка готовятся в отдельных потоках, и примерно через секунду третья строка сообщает, что они готовы:

```
3DAndreas 0.7.1: 38995 map objects from 11339 models, 307 water polygons and 179 surfaces of scriptfiles/3dandreas/world.db, read in 129 ms and built in 144 ms, 2 threads
3DAndreas 0.7.1: 203 models described by scriptfiles/3dandreas/models.json, read in 1.2 ms
3DAndreas 0.7.1: routes on 2304 road and 10913 path junctions, and 20695 tiles of navigation mesh in 56.9 MB, ready in 0.7 s
```

Без `navmesh.db` третья строка заканчивается на `without scriptfiles/3dandreas/navmesh.db`. В базе, собранной до версии 0.7.0, нет троп, поэтому маршрутов она не даёт.

Вместо этого могут появиться два предупреждения:

- `scriptfiles/3dandreas/world.db could not be read, so bodies collide only with each other and with static bodies.` Базы данных нет или она повреждена, и базы ColAndreas тоже не нашлось. Физические объекты работают, но карта пуста.
- `... is a ColAndreas database, so hits carry no surface and there is no water.` Компонент перешёл на `scriptfiles/colandreas/ColAndreas.cadb`. См. [База данных карты](Map-Database-ru).

## Обновление

Замените компонент и инклуд, затем перекомпилируйте скрипты, чтобы пользоваться новым. Скрипт, скомпилированный со старым инклудом, продолжает работать, пока у вызываемых им нативов не изменились аргументы. Аргумент, добавленный в конец натива, в скриптах, скомпилированных раньше, получает значение по умолчанию.

## Дальше

[Настройка](Configuration-ru) перечисляет параметры. [Физические объекты](Physics-Objects-ru) и [Запросы к миру](World-Queries-ru) объясняют две половины компонента.
