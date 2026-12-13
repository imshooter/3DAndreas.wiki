[English](A3D_IsPointInWater) | **Español** | [Português](A3D_IsPointInWater-pt-BR) | [Русский](A3D_IsPointInWater-ru)

Si un punto está en el agua del mapa.

El punto tiene que estar bajo la superficie, sin nada del mapa entre ambos, así que la piscina de un interior colocado sobre la ciudad no inunda las calles de abajo. El agua no guarda en qué interior está, así que para esta comprobación cuenta el mapa de todos los interiores.

```pawn
native bool:A3D_IsPointInWater(Float:x, Float:y, Float:z, &Float:depth = 0.0, worldid = -1);
```

## Parámetros

| Parámetro | Descripción | Por defecto |
| --- | --- | --- |
| `Float:x` | Punto en el eje X. |  |
| `Float:y` | Punto en el eje Y. |  |
| `Float:z` | Punto en el eje Z. |  |
| `&Float:depth` | Cuánto por debajo de la superficie está el punto. | `0.0` |
| `worldid` | Mundo de la geometría del mapa sobre el punto, o `-1` para todos los mundos. | `-1` |

## Devuelve

- `true` si el punto está en el agua.
- `false` si no lo está o si la base de datos no tiene agua.

## Observaciones

`depth` es la altura de la superficie sobre el punto. Un jugador tiene el agua hasta la cintura cuando su posición está a unos `0.0` de profundidad, y está bajo el agua cuando pasa de `1.0`.

Una llamada cuesta cerca de 0,6 microsegundos, rayo incluido.

## Ejemplo

Dice si un jugador está buceando.

```pawn
stock bool:IsDiving(playerid) {
    new
        Float:x,
        Float:y,
        Float:z,
        Float:depth
    ;

    GetPlayerPos(playerid, x, y, z);

    if (!A3D_IsPointInWater(x, y, z, depth)) {
        return false;
    }

    return depth > 1.0;
}
```

## Relacionado

- [A3D_GetWaterLevel](A3D_GetWaterLevel-es): Encuentra la altura del agua en un punto del mapa.
- [A3D_SetBuoyancy](A3D_SetBuoyancy-es): Hace que un objeto con física móvil flote en el agua del mapa.
- [A3D_RayCast](A3D_RayCast-es): Encuentra lo primero que toca un segmento entre dos puntos.
