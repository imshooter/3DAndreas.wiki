[English](Coming-from-ColAndreas) | [Español](Coming-from-ColAndreas-es) | [Português](Coming-from-ColAndreas-pt-BR) | **Русский**

3DAndreas отвечает на те же вопросы, что и ColAndreas, быстрее и с меньшим расходом памяти, и добавляет физику, воду, поверхности, игроков, транспорт и актёров. Цифры — на странице [Производительность](Performance-ru). Код ColAndreas не используется. Компонент только читает его базу данных как запасной вариант.

## Что меняется

- **Никакого вызова при запуске.** Карта готова, когда запускается сервер. `CA_Init` нет.
- **Ответы.** ColAndreas возвращает модель, в которую попал луч, или `0`, если ничего. 3DAndreas возвращает `true` или `false`, а то, во что попал, отдаёт в `type` и `hitid`, с поверхностью в `material`. См. [Типы попаданий](Hit-Types-ru).
- **Вода.** ColAndreas останавливает лучи на воде, как будто это сплошная модель `20000`. 3DAndreas пропускает лучи до дна, если в их флагах нет `A3D_COLLIDE_WATER`, а с ним возвращает `A3D_HIT_WATER`.
- **Удаление зданий.** `CA_RemoveBuilding` работает только до `CA_Init` и сразу во всех мирах. [A3D_RemoveBuilding](A3D_RemoveBuilding-ru) работает в любой момент, во всех мирах или в одном, и его можно отменить.
- **Игроки, транспорт и актёры.** ColAndreas их не видит. 3DAndreas видит, если флаги запроса их не исключают.
- **Кватернионы.** `CA_EulerToQuat` пишет `w` последним. [A3D_EulerToQuaternion](A3D_EulerToQuaternion-ru) пишет его первым, как `GetVehicleRotationQuat`.
- **Модели.** В базе есть модели игры и модели, которые добавляет SA-MP. Моделей, добавленных сервером, в ней нет: компонент читает каждую из её файла .dff, когда натив впервые её запрашивает, поэтому `CA_LoadFromDff` не нужен.

Высоты совпадают. Если вода останавливает лучи, 113 из 120 вертикальных лучей по всей карте дают ту же высоту, что и ColAndreas, а остальные 7 отличаются меньше чем на 5 мм.

## Функция за функцией

| ColAndreas | 3DAndreas |
| --- | --- |
| `CA_Init` | Вызывать ничего не нужно. |
| `CA_RemoveBuilding` | [A3D_RemoveBuilding](A3D_RemoveBuilding-ru) |
| `CA_RestoreBuilding` | [A3D_RestoreBuilding](A3D_RestoreBuilding-ru) |
| `CA_RayCastLine` | [A3D_RayCast](A3D_RayCast-ru) с `A3D_COLLIDE_MAP` и `A3D_COLLIDE_WATER` для тех же ответов. Модель — это `hitid`, когда `type` равен `A3D_HIT_MAP`. |
| `CA_RayCastLineID` | [A3D_RayCast](A3D_RayCast-ru). Статический объект — это `hitid`, когда `type` равен `A3D_HIT_STATIC`. |
| `CA_RayCastLineExtraID` | [A3D_RayCast](A3D_RayCast-ru), затем [A3D_GetExtra](A3D_GetExtra-ru) для объекта, в который попал луч. |
| `CA_RayCastMultiLine` | [A3D_RayCastAll](A3D_RayCastAll-ru). Расстояния вычисляются по точкам. |
| `CA_RayCastLineNormal` | [A3D_RayCastNormal](A3D_RayCastNormal-ru) |
| `CA_RayCastLineAngle` | [A3D_RayCastNormal](A3D_RayCastNormal-ru), затем [A3D_GetSurfaceRotation](A3D_GetSurfaceRotation-ru). |
| `CA_RayCastReflectionVector` | [A3D_RayCastNormal](A3D_RayCastNormal-ru), затем [A3D_GetReflection](A3D_GetReflection-ru). |
| `CA_RayCastLineEx`, `CA_RayCastLineAngleEx` | [A3D_RayCastNormal](A3D_RayCastNormal-ru), затем [A3D_GetPosition](A3D_GetPosition-ru) и [A3D_GetRotation](A3D_GetRotation-ru) статического объекта, в который попал луч. |
| `CA_ContactTest` | [A3D_IsModelColliding](A3D_IsModelColliding-ru). Модель считается своей выпуклой оболочкой. |
| `CA_EulerToQuat`, `CA_QuatToEuler` | [A3D_EulerToQuaternion](A3D_EulerToQuaternion-ru), [A3D_QuaternionToEuler](A3D_QuaternionToEuler-ru), с `w` первым. |
| `CA_GetModelBoundingSphere`, `CA_GetModelBoundingBox` | [A3D_GetModelBoundingSphere](A3D_GetModelBoundingSphere-ru), [A3D_GetModelBoundingBox](A3D_GetModelBoundingBox-ru) |
| `CA_SetObjectExtraID`, `CA_GetObjectExtraID` | [A3D_SetExtra](A3D_SetExtra-ru), [A3D_GetExtra](A3D_GetExtra-ru), с восемью ячейками. |
| `CA_CreateObject` | [A3D_CreateStaticObject](A3D_CreateStaticObject-ru) |
| `CA_DestroyObject` | [A3D_DestroyObject](A3D_DestroyObject-ru) |
| `CA_IsValidObject` | [A3D_IsValidObject](A3D_IsValidObject-ru) |
| `CA_SetObjectPos`, `CA_SetObjectRot` | [A3D_SetPosition](A3D_SetPosition-ru), [A3D_SetRotation](A3D_SetRotation-ru) |
| `CA_CreateObject_DC` и другие стоки `_DC` | `CreateDynamicObject` и [A3D_CreateStaticObject](A3D_CreateStaticObject-ru) в том же месте. |
| `CA_LoadFromDff` | Вызывать ничего не нужно. Пользовательские модели читаются из их файлов .dff. |
| `CA_FindZ_For2DCoord` | [A3D_FindGround](A3D_FindGround-ru) с высоты `700.0` и `depth`, равным `1700.0`. |
| `CA_IsPlayerOnSurface` | [A3D_FindGround](A3D_FindGround-ru) под игроком, сравнённый с его высотой. |
| `CA_IsPlayerInWater` | [A3D_IsPointInWater](A3D_IsPointInWater-ru) в позиции игрока. |
| `CA_IsPlayerNearWater`, `CA_IsPlayerFacingWater` | [A3D_RayCast](A3D_RayCast-ru) с `A3D_COLLIDE_WATER` вокруг игрока или перед ним. |
| `CA_IsPlayerBlocked` | [A3D_SweepSphere](A3D_SweepSphere-ru) перед игроком. |
| `CA_GetRoomHeight` | [A3D_RayCast](A3D_RayCast-ru) вверх и [A3D_FindGround](A3D_FindGround-ru) вниз. |
| `CA_RayCastExplode`, `CA_GetRoomCenter` | Цикл из [A3D_RayCast](A3D_RayCast-ru). |
| `CA_RemoveBarriers`, `CA_RemoveBreakableBuildings` | [A3D_RemoveBuilding](A3D_RemoveBuilding-ru) для каждой модели. |

## База ColAndreas

Сервер, у которого есть только `scriptfiles/colandreas/ColAndreas.cadb`, всё равно запускается: если нет `world.db`, компонент читает этот файл. Тогда у попаданий нет поверхности и нет воды. Как собрать `world.db`, рассказывает страница [База данных карты](Map-Database-ru).
