[English](A3D_SweepSphere) | **Español** | [Português](A3D_SweepSphere-pt-BR) | [Русский](A3D_SweepSphere-ru)

Mueve una esfera a lo largo de un segmento y encuentra dónde toca algo por primera vez.

Como `A3D_RayCast`, pero para algo con tamaño: una cámara que no debe entrar en las paredes, o el lugar donde se detendría un objeto lanzado.

```pawn
native bool:A3D_SweepSphere(
    Float:radius,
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
| `Float:radius` | Radio de la esfera. |  |
| `Float:startX` | Inicio de su centro en el eje X. |  |
| `Float:startY` | Inicio en el eje Y. |  |
| `Float:startZ` | Inicio en el eje Z. |  |
| `Float:endX` | Final de su centro en el eje X. |  |
| `Float:endY` | Final en el eje Y. |  |
| `Float:endZ` | Final en el eje Z. |  |
| `&Float:x` | Centro donde se detiene en el eje X, o el final si no toca nada. |  |
| `&Float:y` | Centro en el eje Y. |  |
| `&Float:z` | Centro en el eje Z. |  |
| `&A3D_HIT:type` | Lo que tocó. | `A3D_HIT_MAP` |
| `&hitid` | Modelo del objeto del mapa, o el objeto con física, objeto estático, jugador, vehículo o actor tocado. | `0` |
| `&material` | Superficie del juego tocada, consulta `A3D_GetMaterialName`. | `0` |
| `worldid` | Mundo virtual en el que buscar, o `-1` para todos los mundos. | `-1` |
| `A3D_COLLIDE:flags` | Lo que puede tocar la esfera. | `A3D_COLLIDE_ALL` |
| `interiorid` | Interior al que se aplica, o `-1` para todos los interiores. | `-1` |

## Devuelve

- `true` si la esfera tocó algo.
- `false` si llegó al final o si el radio no es positivo.

## Observaciones

Un rayo no tiene grosor y se cuela por huecos en los que un objeto real no cabría. Un barrido mueve una esfera entera a lo largo del segmento y la detiene en el primer contacto, con `x`, `y` y `z` en su centro en ese momento. Si no toca nada, se escribe el final del segmento y la native devuelve `false`, así que el punto siempre sirve.

Con `A3D_COLLIDE_WATER`, el barrido también se detiene donde su centro llega a la superficie del agua. Todo lo demás funciona como en [A3D_RayCast](A3D_RayCast-es).

## Ejemplo

Coloca una cámara detrás de un jugador sin dejar que entre en una pared.

```pawn
stock SetCameraBehind(playerid, Float:distance) {
    new
        Float:x,
        Float:y,
        Float:z,
        Float:angle,
        Float:cameraX,
        Float:cameraY,
        Float:cameraZ
    ;

    GetPlayerPos(playerid, x, y, z);
    GetPlayerFacingAngle(playerid, angle);
    A3D_SweepSphere(
        0.3,

        x,
        y,
        z + 0.8,

        x + distance * floatsin(angle, degrees),
        y - distance * floatcos(angle, degrees),
        z + 1.5,

        cameraX,
        cameraY,
        cameraZ,

        .worldid = GetPlayerVirtualWorld(playerid),
        .flags = A3D_COLLIDE_MAP | A3D_COLLIDE_STATIC
    );
    SetPlayerCameraPos(playerid, cameraX, cameraY, cameraZ);
    SetPlayerCameraLookAt(playerid, x, y, z + 0.8);
}
```

## Relacionado

- [A3D_RayCast](A3D_RayCast-es): Encuentra lo primero que toca un segmento entre dos puntos.
- [A3D_OverlapSphere](A3D_OverlapSphere-es): Encuentra todo lo que solapa una esfera.
- [A3D_PredictTrajectory](A3D_PredictTrajectory-es): Sigue algo lanzado, como una granada, y encuentra dónde cae primero.
