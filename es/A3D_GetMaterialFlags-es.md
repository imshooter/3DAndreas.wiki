[English](A3D_GetMaterialFlags) | **Español** | [Português](A3D_GetMaterialFlags-pt-BR) | [Русский](A3D_GetMaterialFlags-ru)

Encuentra lo que dice el juego de una superficie, como si las balas la atraviesan o si es arena, vidrio o escalera.

```pawn
native A3D_MATERIAL:A3D_GetMaterialFlags(material);
```

## Parámetros

| Parámetro | Descripción |
| --- | --- |
| `material` | Superficie que se lee. |

## Devuelve

- Los flags de la superficie.
- `A3D_MATERIAL:0` si no existe esa superficie o si la base de datos no tiene superficies.

## Observaciones

Cada flag es una columna de `surfinfo.dat` que no es cero para esa superficie. [Superficies](Surfaces-es) lista los flags de cada superficie. Los que más usan los scripts:

| Flag | Significado |
| --- | --- |
| `A3D_MATERIAL_SHOOT_THROUGH` | Las balas la atraviesan, como una valla de alambre. |
| `A3D_MATERIAL_SEE_THROUGH` | La vista la atraviesa, como una valla o un vidrio. |
| `A3D_MATERIAL_GLASS` | La superficie es vidrio. |
| `A3D_MATERIAL_STAIRS` | La superficie es un peldaño de escalera. |
| `A3D_MATERIAL_SAND` | La superficie es arena. |
| `A3D_MATERIAL_WATER` | La superficie es agua, como una fuente. |
| `A3D_MATERIAL_NO_SPRINT` | Los jugadores no pueden correr a toda velocidad sobre ella. |
| `A3D_MATERIAL_CLIMBABLE` | Los jugadores pueden escalarla. |

## Ejemplo

Un disparo que atraviesa vallas de alambre y se detiene en la primera pared.

```pawn
stock bool:GetShotEnd(
    Float:x1,
    Float:y1,
    Float:z1,
    Float:x2,
    Float:y2,
    Float:z2,
    &Float:endX,
    &Float:endY,
    &Float:endZ
) {
    new
        Float:x[16],
        Float:y[16],
        Float:z[16],
        A3D_HIT:types[16],
        hitids[16],
        materials[16]
    ;

    new const
        count = A3D_RayCastAll(
            x1,
            y1,
            z1,

            x2,
            y2,
            z2,

            x,
            y,
            z,

            types,
            hitids,
            materials
        )
    ;

    for (new i; i != count; ++i) {
        if ((A3D_GetMaterialFlags(materials[i]) & A3D_MATERIAL_SHOOT_THROUGH) != A3D_MATERIAL:0) {
            continue;
        }

        endX = x[i];
        endY = y[i];
        endZ = z[i];

        return true;
    }

    return false;
}
```

## Relacionado

- [A3D_GetMaterialName](A3D_GetMaterialName-es): Encuentra el nombre que el juego da a una superficie, como `TARMAC` o `GRASS_SHORT_LUSH`.
- [A3D_RayCastAll](A3D_RayCastAll-es): Encuentra todo lo que toca un segmento, primero lo más cercano.
