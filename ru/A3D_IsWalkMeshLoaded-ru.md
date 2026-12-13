[English](A3D_IsWalkMeshLoaded) | [Español](A3D_IsWalkMeshLoaded-es) | [Português](A3D_IsWalkMeshLoaded-pt-BR) | **Русский**

Прочитана ли навигационная сетка. Вызов во время запуска сервера ждёт её.

```pawn
native bool:A3D_IsWalkMeshLoaded();
```

## Примечания

Сетка читается в отдельном потоке при запуске сервера примерно за полсекунды, а вызов, сделанный раньше, её ждёт. `false` означает, что `navmesh.db` нет или его не удалось прочитать. Что именно произошло, пишет лог сервера, когда маршруты готовы. См. [Навигационная сетка](Navigation-Mesh-ru).

## Пример

```pawn
public OnGameModeInit() {
    if (!A3D_IsWalkMeshLoaded()) {
        print("Walks keep to the paths, as there is no navigation mesh.");
    }

    return 1;
}
```

## См. также

- [A3D_GetNearestWalkPoint](A3D_GetNearestWalkPoint-ru): Находит ближайшую точку навигационной сетки, где может стоять пешеход.
- [A3D_FindRoute](A3D_FindRoute-ru): Находит лучший маршрут между двумя точками по путям игры.
