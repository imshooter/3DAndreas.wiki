[English](A3D_GetWaterLevel) | **Español** | [Português](A3D_GetWaterLevel-pt-BR) | [Русский](A3D_GetWaterLevel-ru)

Encuentra la altura del agua en un punto del mapa.

Donde dos masas de agua cubren el punto, cuenta la más alta. Más allá de los bordes del mapa está el mar a `0.0`, como en el juego. El nivel es el del agua en calma, sin olas.

```pawn
native bool:A3D_GetWaterLevel(Float:x, Float:y, &Float:level);
```

## Parámetros

| Parámetro | Descripción |
| --- | --- |
| `Float:x` | Punto en el eje X. |
| `Float:y` | Punto en el eje Y. |
| `&Float:level` | Altura de la superficie del agua. |

## Devuelve

- `true` si el agua cubre el punto.
- `false` si ninguna agua lo cubre o si la base de datos no tiene agua.

## Observaciones

El agua son los 307 polígonos de `water.dat` en la [base de datos del mapa](Map-Database-es). El nivel no tiene en cuenta lo que hay sobre el punto, así que un punto bajo un techo o dentro de un edificio junto a una piscina sigue recibiendo el nivel de la piscina. [A3D_IsPointInWater](A3D_IsPointInWater-es) comprueba que el punto esté de verdad en el agua.

Una llamada cuesta cerca de 0,2 microsegundos.

## Ejemplo

Coloca un barco sobre el agua donde un jugador está parado en un muelle.

```pawn
stock SpawnBoatHere(playerid) {
    new
        Float:x,
        Float:y,
        Float:z,
        Float:level
    ;

    GetPlayerPos(playerid, x, y, z);

    if (!A3D_GetWaterLevel(x, y, level)) {
        return INVALID_VEHICLE_ID;
    }

    return CreateVehicle(473, x, y, level + 0.5, 0.0, -1, -1, 60);
}
```

## Relacionado

- [A3D_IsPointInWater](A3D_IsPointInWater-es): Si un punto está en el agua del mapa.
- [A3D_SetBuoyancy](A3D_SetBuoyancy-es): Hace que un objeto con física móvil flote en el agua del mapa.
