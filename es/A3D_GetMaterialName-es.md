[English](A3D_GetMaterialName) | **Español** | [Português](A3D_GetMaterialName-pt-BR) | [Русский](A3D_GetMaterialName-ru)

Encuentra el nombre que el juego da a una superficie, como `TARMAC` o `GRASS_SHORT_LUSH`.

```pawn
native bool:A3D_GetMaterialName(material, name[], size = sizeof (name));
```

## Parámetros

| Parámetro | Descripción | Por defecto |
| --- | --- | --- |
| `material` | Superficie, tal como la dan las natives que tocan algo. |  |
| `name[]` | El nombre. |  |
| `size` | Espacio en `name`. | `sizeof (name)` |

## Devuelve

- `true` si se escribió el nombre.
- `false` si no existe esa superficie o si la base de datos no tiene superficies.

## Observaciones

Los nombres son los de `surfinfo.dat`, como `TARMAC`, `GRASS_SHORT_LUSH` o `WOOD_SOLID`. [Superficies](Surfaces-es) lista las 179. Los jugadores tienen `PED` y los vehículos `CAR`.

Una base de datos de ColAndreas no tiene superficies, y la native devuelve `false`.

## Ejemplo

Le dice a un jugador sobre qué está parado.

```pawn
stock TellGround(playerid) {
    new
        Float:x,
        Float:y,
        Float:z,
        Float:hitX,
        Float:hitY,
        Float:hitZ,
        A3D_HIT:type,
        hitid,
        material,
        name[32]
    ;

    GetPlayerPos(playerid, x, y, z);

    if (!A3D_RayCast(
        x,
        y,
        z,

        x,
        y,
        z - 3.0,

        hitX,
        hitY,
        hitZ,

        type,
        hitid,
        material,

        .flags = A3D_COLLIDE_MAP
    )) {
        return;
    }

    if (!A3D_GetMaterialName(material, name)) {
        return;
    }

    SendClientMessage(playerid, -1, "You stand on %s.", name);
}
```

## Relacionado

- [A3D_GetMaterialFlags](A3D_GetMaterialFlags-es): Encuentra lo que dice el juego de una superficie, como si las balas la atraviesan o si es arena, vidrio o escalera.
- [A3D_RayCast](A3D_RayCast-es): Encuentra lo primero que toca un segmento entre dos puntos.
