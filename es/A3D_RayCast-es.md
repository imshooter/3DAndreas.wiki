[English](A3D_RayCast) | **Español** | [Português](A3D_RayCast-pt-BR) | [Русский](A3D_RayCast-ru)

Encuentra lo primero que toca un segmento entre dos puntos.

El mapa se toca por los dos lados de sus superficies, porque la colisión del juego tiene una sola cara. Las zonas nunca se tocan, los jugadores solo a pie, y un segmento que empieza dentro de una caja, una esfera, un jugador o un vehículo sale sin verlo.

```pawn
native bool:A3D_RayCast(
    Float:startX,
    Float:startY,
    Float:startZ,
    Float:endX,
    Float:endY,
    Float:endZ,
    &Float:x,
    &Float:y,
    &Float:z,
    &A3D_HIT:type = A3D_HIT_MAP,
    &hitid = 0,
    &material = 0,
    worldid = -1,
    A3D_COLLIDE:flags = A3D_COLLIDE_ALL,
    interiorid = -1
);
```

## Parámetros

| Parámetro | Descripción | Por defecto |
| --- | --- | --- |
| `Float:startX` | Inicio del segmento en el eje X. |  |
| `Float:startY` | Inicio en el eje Y. |  |
| `Float:startZ` | Inicio en el eje Z. |  |
| `Float:endX` | Final del segmento en el eje X. |  |
| `Float:endY` | Final en el eje Y. |  |
| `Float:endZ` | Final en el eje Z. |  |
| `&Float:x` | Punto tocado en el eje X. |  |
| `&Float:y` | Punto tocado en el eje Y. |  |
| `&Float:z` | Punto tocado en el eje Z. |  |
| `&A3D_HIT:type` | Lo que se tocó. | `A3D_HIT_MAP` |
| `&hitid` | Modelo del objeto del mapa, o el objeto con física, objeto estático, jugador, vehículo o actor tocado. | `0` |
| `&material` | Superficie del juego tocada, consulta `A3D_GetMaterialName`. | `0` |
| `worldid` | Mundo virtual en el que buscar, o `-1` para todos los mundos. | `-1` |
| `A3D_COLLIDE:flags` | Lo que puede tocar el segmento. | `A3D_COLLIDE_ALL` |
| `interiorid` | Interior al que se aplica, o `-1` para todos los interiores. | `-1` |

## Devuelve

- `true` si se tocó algo.
- `false` si el segmento está libre.

## Observaciones

El segmento se recorre desde su inicio hasta su final y se guarda el impacto más cercano. [Consultas al mundo](World-Queries-es) cubre lo que comparten todas las consultas. En resumen:

- El mapa se toca por los dos lados de sus caras, así que un rayo lanzado desde dentro de un edificio choca con sus paredes. Las esferas, las cajas, los jugadores, los vehículos y los actores solo se tocan desde fuera, así que un rayo que empieza dentro de un jugador sale sin verlo.
- `hitid` es el modelo de un objeto del mapa, el id de un objeto con física o de un objeto estático, o el id del jugador, vehículo o actor tocado. Consulta [Tipos de impacto](Hit-Types-es).
- `material` es la superficie del juego tocada, de `0` a `178`. Consulta [Superficies](Surfaces-es).
- El agua solo detiene el rayo cuando `flags` incluye `A3D_COLLIDE_WATER`. Un impacto en el agua da `A3D_HIT_WATER`, con `0` como id y como superficie.
- Las zonas nunca se tocan, y los jugadores solo mientras van a pie. Un jugador dentro de un vehículo está dentro de su caja.

Un rayo de 100 metros cuesta cerca de 1,6 microsegundos. Consulta [Rendimiento](Performance-es).

## Ejemplo

Le dice a un jugador qué tiene delante.

```pawn
public OnPlayerCommandText(playerid, cmdtext[]) {
    if (strcmp(cmdtext, "/ahead", true) == 0) {
        new
            Float:x,
            Float:y,
            Float:z,
            Float:angle,
            Float:hitX,
            Float:hitY,
            Float:hitZ,
            A3D_HIT:type,
            hitid,
            material
        ;

        GetPlayerPos(playerid, x, y, z);
        GetPlayerFacingAngle(playerid, angle);

        if (!A3D_RayCast(
            x,
            y,
            z + 0.5,

            x - 50.0 * floatsin(angle, degrees),
            y + 50.0 * floatcos(angle, degrees),
            z + 0.5,

            hitX,
            hitY,
            hitZ,

            type,
            hitid,
            material,
            GetPlayerVirtualWorld(playerid)
        )) {
            SendClientMessage(playerid, -1, "Nothing within 50 metres ahead.");

            return 1;
        }

        SendClientMessage(
            playerid,
            -1,
            "Something of type %i with id %i stands %.1f metres ahead.",
            _:type,
            hitid,
            GetPlayerDistanceFromPoint(playerid, hitX, hitY, hitZ)
        );

        return 1;
    }

    return 0;
}
```

## Relacionado

- [A3D_RayCastNormal](A3D_RayCastNormal-es): Encuentra lo primero que toca un segmento y la dirección hacia la que mira su superficie en ese punto.
- [A3D_RayCastAll](A3D_RayCastAll-es): Encuentra todo lo que toca un segmento, primero lo más cercano.
- [A3D_IsLineOfSight](A3D_IsLineOfSight-es): Si no hay nada entre dos puntos.
- [A3D_FindGround](A3D_FindGround-es): Encuentra el suelo bajo un punto.
- [A3D_SweepSphere](A3D_SweepSphere-es): Mueve una esfera a lo largo de un segmento y encuentra dónde toca algo por primera vez.
