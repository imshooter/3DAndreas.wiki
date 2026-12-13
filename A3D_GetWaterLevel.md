**English** | [Español](A3D_GetWaterLevel-es) | [Português](A3D_GetWaterLevel-pt-BR) | [Русский](A3D_GetWaterLevel-ru)

Find the height of the water at a point of the map.

Where two pools cover the point, the higher one counts. Past the edges of the map lies the sea at `0.0`, as in the game. The level is that of calm water, without waves.

```pawn
native bool:A3D_GetWaterLevel(Float:x, Float:y, &Float:level);
```

## Parameters

| Parameter | Description |
| --- | --- |
| `Float:x` | Point on the X axis. |
| `Float:y` | Point on the Y axis. |
| `&Float:level` | Height of the surface of the water. |

## Returns

- `true` when water covers the point.
- `false` when no water covers it, or the database has no water.

## Remarks

The water is the 307 polygons of `water.dat` in the [map database](Map-Database). The level ignores what stands over the point, so a point under a roof or inside a building near a pool still gets the level of the pool. [A3D_IsPointInWater](A3D_IsPointInWater) checks that the point really is in the water.

A call costs about 0.2 microseconds.

## Example

Puts a boat on the water where a player stands on a pier.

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

## Related

- [A3D_IsPointInWater](A3D_IsPointInWater): Whether a point lies in the water of the map.
- [A3D_SetBuoyancy](A3D_SetBuoyancy): Make a moving physics object float in the water of the map.
