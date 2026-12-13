[English](A3D_FindGround) | **Español** | [Português](A3D_FindGround-pt-BR) | [Русский](A3D_FindGround-ru)

Encuentra el suelo bajo un punto.

Mira hacia abajo desde el punto, así que bajo un puente o dentro de un edificio encuentra el piso de abajo y no el techo de arriba.

```pawn
native bool:A3D_FindGround(
    Float:x,
    Float:y,
    Float:z,
    &Float:groundZ,
    worldid = -1,
    A3D_COLLIDE:flags = A3D_COLLIDE_MAP | A3D_COLLIDE_STATIC,
    Float:depth = 1000.0,
    interiorid = -1
);
```

## Parámetros

| Parámetro | Descripción | Por defecto |
| --- | --- | --- |
| `Float:x` | Punto en el eje X. |  |
| `Float:y` | Punto en el eje Y. |  |
| `Float:z` | Punto en el eje Z, donde empieza la búsqueda. |  |
| `&Float:groundZ` | Altura del suelo. |  |
| `worldid` | Mundo virtual en el que buscar, o `-1` para todos los mundos. | `-1` |
| `A3D_COLLIDE:flags` | Lo que cuenta como suelo: el mapa y los objetos estáticos por defecto. | `A3D_COLLIDE_MAP | A3D_COLLIDE_STATIC` |
| `Float:depth` | Hasta qué profundidad buscar. | `1000.0` |
| `interiorid` | Interior al que se aplica, o `-1` para todos los interiores. | `-1` |

## Devuelve

- `true` si se encontró el suelo.
- `false` si no hay nada debajo dentro de `depth`.

## Observaciones

La búsqueda baja en línea recta desde el punto, así que empiézala un poco por encima de donde se espera el suelo, como la posición de un jugador. Una búsqueda desde lo alto del cielo encuentra tejados, puentes y los interiores que el juego coloca en el cielo antes que el suelo.

Desde la 0.8.6, el mapa se lee de columnas que un hilo llena una vez que el servidor está en marcha, en cerca de un microsegundo y con la precisión de un rayo. Los cuerpos estáticos y los demás tipos de `flags` siguen saliendo del mundo físico, y mientras las columnas no están listas, la búsqueda es un rayo.

`CA_FindZ_For2DCoord` de ColAndreas busca desde una altura de `700.0` hasta `-1000.0`. La misma búsqueda aquí es un punto a `700.0` con un `depth` de `1700.0` y `A3D_COLLIDE_MAP` como flags.

## Ejemplo

Deja un objeto en el suelo bajo un jugador, apoyado sobre su punto más bajo.

```pawn
stock DropModel(playerid, modelid) {
    new
        Float:x,
        Float:y,
        Float:z,
        Float:groundZ,
        Float:minX,
        Float:minY,
        Float:minZ,
        Float:maxX,
        Float:maxY,
        Float:maxZ
    ;

    GetPlayerPos(playerid, x, y, z);

    if (!A3D_FindGround(x, y, z, groundZ, GetPlayerVirtualWorld(playerid))) {
        return INVALID_OBJECT_ID;
    }

    A3D_GetModelBoundingBox(modelid, minX, minY, minZ, maxX, maxY, maxZ);

    return CreateObject(modelid, x, y, groundZ - minZ, 0.0, 0.0, 0.0);
}
```

## Relacionado

- [A3D_RayCast](A3D_RayCast-es): Encuentra lo primero que toca un segmento entre dos puntos.
- [A3D_FindRandomPoint](A3D_FindRandomPoint-es): Encuentra un lugar aleatorio en el suelo alrededor de un punto donde quepa algo, como un spawn o un ítem tirado.
- [A3D_GetModelBoundingBox](A3D_GetModelBoundingBox-es): Encuentra la caja que contiene un modelo, alrededor de su posición.
