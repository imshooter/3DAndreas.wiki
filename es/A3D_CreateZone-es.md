[English](A3D_CreateZone) | **Español** | [Português](A3D_CreateZone-pt-BR) | [Русский](A3D_CreateZone-ru)

Crea una zona con forma de caja que avisa cuándo entran y salen de ella los objetos con física móviles.

Una zona no detiene nada. `A3D_OnEntered` y `A3D_OnLeft` se llaman en el script que la creó. Un objeto que queda en reposo dentro de la zona sigue dentro hasta que sale.

```pawn
native Physic:A3D_CreateZone(
    Float:sizeX,
    Float:sizeY,
    Float:sizeZ,
    Float:x,
    Float:y,
    Float:z,
    Float:rx = 0.0,
    Float:ry = 0.0,
    Float:rz = 0.0,
    worldid = -1,
    interiorid = -1
);
```

## Parámetros

| Parámetro | Descripción | Por defecto |
| --- | --- | --- |
| `Float:sizeX` | Tamaño en el eje X. |  |
| `Float:sizeY` | Tamaño en el eje Y. |  |
| `Float:sizeZ` | Tamaño en el eje Z. |  |
| `Float:x` | Posición en el eje X. |  |
| `Float:y` | Posición en el eje Y. |  |
| `Float:z` | Posición en el eje Z. |  |
| `Float:rx` | Rotación en el eje X. | `0.0` |
| `Float:ry` | Rotación en el eje Y. | `0.0` |
| `Float:rz` | Rotación en el eje Z. | `0.0` |
| `worldid` | Mundo virtual que vigila, o `-1` para todos los mundos. | `-1` |
| `interiorid` | Interior al que pertenece, o `-1` para todos los interiores. | `-1` |

## Devuelve

- La zona.
- `INVALID_PHYSIC_ID` si un tamaño no es positivo o si el mundo está lleno.

## Observaciones

Una zona no detiene nada y ninguna consulta la encuentra. Solo avisa de los objetos con física móviles. Los jugadores, los vehículos, los actores y los objetos estáticos nunca entran en ella.

[A3D_OnEntered](A3D_OnEntered-es) se llama cuando un objeto empieza a solaparse con la zona y [A3D_OnLeft](A3D_OnLeft-es), cuando deja de hacerlo. Un objeto que queda en reposo dentro de una zona sigue dentro, y su siguiente movimiento no llama a nada hasta que sale. Una zona creada sobre un objeto que ya está dentro llama a [A3D_OnEntered](A3D_OnEntered-es) en el siguiente paso. Las llamadas llegan después del paso que vio el cambio, en el script que creó la zona. Los filtros de colisión del objeto no importan: una zona ve todos los objetos móviles de su mundo.

Usa zonas para porterías, troneras, canastas y los bordes de un área de juego.

## Ejemplo

Cuenta los goles de un juego de pelota.

```pawn
static
    Physic:gGoal,
    gGoals
;

public OnGameModeInit() {
    gGoal = A3D_CreateZone(1.0, 7.3, 2.4, 1750.0, -2500.0, 13.75);

    return 1;
}

public A3D_OnEntered(Physic:zoneid, Physic:physicid) {
    if (zoneid != gGoal) {
        return 1;
    }

    SendClientMessageToAll(-1, "Goal number %i!", ++gGoals);

    return 1;
}
```

## Relacionado

- [A3D_CreateZoneSphere](A3D_CreateZoneSphere-es): Crea una zona con forma de esfera que avisa cuándo entran y salen de ella los objetos con física móviles.
- [A3D_OnEntered](A3D_OnEntered-es): Un objeto con física móvil entró en una zona.
- [A3D_OnLeft](A3D_OnLeft-es): Un objeto con física móvil salió de una zona.
- [A3D_DestroyObject](A3D_DestroyObject-es): Destruye un objeto con física, un objeto estático o una zona, y el objeto global que lo muestra.
