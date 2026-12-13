[English](A3D_PredictTrajectory) | **Español** | [Português](A3D_PredictTrajectory-pt-BR) | [Русский](A3D_PredictTrajectory-ru)

Sigue algo lanzado, como una granada, y encuentra dónde cae primero.

La trayectoria es la curva del lanzamiento bajo `gravity`, sin resistencia del aire. Con un `radius`, se sigue una esfera de ese tamaño y el punto es su centro cuando toca algo. Empieza fuera del que lanza, o deja `A3D_COLLIDE_PLAYERS` fuera de `flags`.

```pawn
native bool:A3D_PredictTrajectory(
    Float:x,
    Float:y,
    Float:z,
    Float:vx,
    Float:vy,
    Float:vz,
    &Float:hitX,
    &Float:hitY,
    &Float:hitZ,
    &Float:time = 0.0,
    &A3D_HIT:type = A3D_HIT_MAP,
    &hitid = 0,
    &material = 0,
    Float:radius = 0.0,
    Float:gravity = 9.81,
    Float:duration = 10.0,
    worldid = -1,
    A3D_COLLIDE:flags = A3D_COLLIDE_ALL,
    interiorid = -1
);
```

## Parámetros

| Parámetro | Descripción | Por defecto |
| --- | --- | --- |
| `Float:x` | Inicio en el eje X. |  |
| `Float:y` | Inicio en el eje Y. |  |
| `Float:z` | Inicio en el eje Z. |  |
| `Float:vx` | Velocidad en el eje X, en metros por segundo. |  |
| `Float:vy` | Velocidad en el eje Y. |  |
| `Float:vz` | Velocidad en el eje Z. |  |
| `&Float:hitX` | Punto donde cae, en el eje X. |  |
| `&Float:hitY` | Punto en el eje Y. |  |
| `&Float:hitZ` | Punto en el eje Z. |  |
| `&Float:time` | Segundos que vuela. | `0.0` |
| `&A3D_HIT:type` | Sobre qué cae. | `A3D_HIT_MAP` |
| `&hitid` | Modelo del objeto del mapa, o el objeto con física, objeto estático, jugador, vehículo o actor. | `0` |
| `&material` | Superficie del juego sobre la que cae. | `0` |
| `Float:radius` | Radio de lo que se lanza, o `0.0` para un punto. | `0.0` |
| `Float:gravity` | Gravedad en metros por segundo al cuadrado. | `9.81` |
| `Float:duration` | Vuelo más largo que se sigue, en segundos. | `10.0` |
| `worldid` | Mundo virtual en el que buscar, o `-1` para todos los mundos. | `-1` |
| `A3D_COLLIDE:flags` | Sobre qué puede caer. | `A3D_COLLIDE_ALL` |
| `interiorid` | Interior al que se aplica, o `-1` para todos los interiores. | `-1` |

## Devuelve

- `true` si cae dentro de `duration`.
- `false` si sigue volando o si cae por debajo de `3dandreas.floor`.

## Cómo funciona

El vuelo se corta en pasos de 1/30 de segundo. Cada paso sigue la línea recta entre dos puntos de la curva, como un rayo o, con un `radius`, como un barrido de esfera. Un paso se aparta de la curva menos de dos milímetros con la gravedad del juego, así que el punto de caída está sobre la curva. `time` se mide a lo largo del paso en el que cae.

El lanzamiento no tiene resistencia del aire ni rebote. El primer contacto es la caída. La búsqueda termina en `duration` o cuando la trayectoria baja de `3dandreas.floor`.

Un lanzamiento que cae a 60 metros cuesta cerca de 60 microsegundos.

## Notas

- Empieza el lanzamiento fuera del que lanza, o deja `A3D_COLLIDE_PLAYERS` fuera de los flags; si no, cae sobre el propio lanzador al instante.
- Con `A3D_COLLIDE_WATER` en los flags, el lanzamiento cae sobre el agua. Sin él, cae en el fondo.
- El resultado coincide con un objeto con física lanzado igual solo hasta que toca algo por primera vez, porque después el objeto rebota y rueda.

## Ejemplo

Marca dónde caería una granada lanzada hacia donde mira la cámara.

```pawn
stock MarkGrenade(playerid) {
    new
        Float:x,
        Float:y,
        Float:z,
        Float:frontX,
        Float:frontY,
        Float:frontZ,
        Float:hitX,
        Float:hitY,
        Float:hitZ,
        Float:time,
        A3D_HIT:type,
        hitid,
        material
    ;

    GetPlayerPos(playerid, x, y, z);
    GetPlayerCameraFrontVector(playerid, frontX, frontY, frontZ);

    if (!A3D_PredictTrajectory(
        x,
        y,
        z + 0.7,

        frontX * 15.0,
        frontY * 15.0,
        frontZ * 15.0 + 4.0,

        hitX,
        hitY,
        hitZ,

        time,
        type,
        hitid,
        material,
        0.1,

        .worldid = GetPlayerVirtualWorld(playerid),
        .flags = A3D_COLLIDE_ALL & ~A3D_COLLIDE_PLAYERS
    )) {
        return;
    }

    SetPlayerCheckpoint(playerid, hitX, hitY, hitZ, 1.0);
}
```

## Relacionado

- [A3D_SweepSphere](A3D_SweepSphere-es): Mueve una esfera a lo largo de un segmento y encuentra dónde toca algo por primera vez.
- [A3D_RayCast](A3D_RayCast-es): Encuentra lo primero que toca un segmento entre dos puntos.
- [A3D_SetGravity](A3D_SetGravity-es): Fija con cuánta fuerza cae un objeto con física móvil.
