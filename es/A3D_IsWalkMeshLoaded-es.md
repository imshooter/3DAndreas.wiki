[English](A3D_IsWalkMeshLoaded) | **Español** | [Português](A3D_IsWalkMeshLoaded-pt-BR) | [Русский](A3D_IsWalkMeshLoaded-ru)

Si se leyó la malla de navegación. Una llamada hecha mientras arranca el servidor espera a que termine.

```pawn
native bool:A3D_IsWalkMeshLoaded();
```

## Observaciones

La malla se lee en un hilo propio al arrancar el servidor, en cerca de medio segundo, y una llamada hecha antes espera a que termine. `false` significa que no hay `navmesh.db` o que no se pudo leer. El log del servidor dice cuál de las dos cuando las rutas están listas. Consulta [Malla de navegación](Navigation-Mesh-es).

## Ejemplo

```pawn
public OnGameModeInit() {
    if (!A3D_IsWalkMeshLoaded()) {
        print("Walks keep to the paths, as there is no navigation mesh.");
    }

    return 1;
}
```

## Relacionado

- [A3D_GetNearestWalkPoint](A3D_GetNearestWalkPoint-es): Encuentra el punto más cercano de la malla de navegación, donde puede estar de pie un peatón.
- [A3D_FindRoute](A3D_FindRoute-es): Encuentra la mejor ruta entre dos puntos por los caminos del juego.
