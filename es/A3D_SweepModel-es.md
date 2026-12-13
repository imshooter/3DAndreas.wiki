[English](A3D_SweepModel) | **Español** | [Português](A3D_SweepModel-pt-BR) | [Русский](A3D_SweepModel-ru)

Mueve un modelo, tal como lo dibuja el juego, a lo largo de un segmento y encuentra dónde toca algo por primera vez, como un objeto que se baja hasta que queda apoyado en una mesa o en el suelo.

```pawn
native bool:A3D_SweepModel(
    modelid,
    Float:startX,
    Float:startY,
    Float:startZ,
    Float:endX,
    Float:endY,
    Float:endZ,
    Float:rx,
    Float:ry,
    Float:rz,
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
| `modelid` | Modelo que se mueve, incluidos los modelos personalizados. |  |
| `Float:startX` | Inicio de su posición en el eje X. |  |
| `Float:startY` | Inicio en el eje Y. |  |
| `Float:startZ` | Inicio en el eje Z. |  |
| `Float:endX` | Final de su posición en el eje X. |  |
| `Float:endY` | Final en el eje Y. |  |
| `Float:endZ` | Final en el eje Z. |  |
| `Float:rx` | Rotación del modelo en el eje X. |  |
| `Float:ry` | Rotación del modelo en el eje Y. |  |
| `Float:rz` | Rotación del modelo en el eje Z. |  |
| `&Float:x` | Posición donde se detiene en el eje X, o el final si no toca nada. |  |
| `&Float:y` | Posición en el eje Y. |  |
| `&Float:z` | Posición en el eje Z. |  |
| `&A3D_HIT:type` | Lo que tocó. | `A3D_HIT_MAP` |
| `&hitid` | Modelo del objeto del mapa, o el objeto con física, objeto estático, jugador, vehículo o actor tocado. | `0` |
| `&material` | Superficie del juego tocada, consulta `A3D_GetMaterialName`. | `0` |
| `worldid` | Mundo virtual en el que buscar, o `-1` para todos los mundos. | `-1` |
| `A3D_COLLIDE:flags` | Lo que puede tocar el modelo. | `A3D_COLLIDE_ALL` |
| `interiorid` | Interior al que se aplica, o `-1` para todos los interiores. | `-1` |

## Devuelve

- `true` si el modelo tocó algo.
- `false` si llegó al final, si la base de datos no sabe cómo se dibuja el modelo o si la rotación no es finita.

## Observaciones

El modelo es la envolvente convexa de lo que dibuja su archivo .dff, girada con la rotación, tal como la lee [A3D_GetModelVisualBox](A3D_GetModelVisualBox-es). Mientras que [A3D_SweepSphere](A3D_SweepSphere-es) mueve una bola, esta native mueve la forma que ve el jugador, así que un objeto se detiene con su propia esquina contra una pared y queda apoyado en el borde de una mesa de la que sobresale. Si no toca nada, se escribe el final del segmento y la native devuelve `false`, así que el punto siempre sirve. No toca el agua.

Un modelo que empieza dentro de algo se detiene donde empieza. Lo que solo toca sin estar en su camino, como una pared por la que baja o un suelo desde el que sube, no lo detiene. Así, a un barrido hacia adelante que termina contra una pared le puede seguir un barrido hacia abajo pegado a ella.

Dos barridos dejan un objeto delante de un jugador. El primero, hacia adelante desde las manos, lo detiene antes de las paredes y de las mesas tan altas como las manos. El segundo, hacia abajo, lo apoya sobre lo que haya bajo toda su forma. Cada uno tarda de 0,5 a 5,5 microsegundos; lo máximo, en el centro de Los Santos, donde el mapa es más denso.

## Ejemplo

Deja un arma delante de un jugador, primero hacia adelante desde las manos y luego hacia abajo.

```pawn
#define GUN_MODEL                       (355)
#define DROP_DISTANCE                   (0.85)
#define HAND_HEIGHT                     (0.2)
#define DROP_DEPTH                      (3.0)

stock PutGunDown(playerid) {
    new
        Float:x,
        Float:y,
        Float:z,
        Float:angle,
        Float:rx,
        Float:ry,
        Float:rz
    ;

    GetPlayerPos(playerid, x, y, z);
    GetPlayerFacingAngle(playerid, angle);

    if (!A3D_GetModelRestRotation(GUN_MODEL, 90.0, 0.0, angle, rx, ry, rz)) {
        return INVALID_OBJECT_ID;
    }

    new const
        Float:handZ = z + HAND_HEIGHT,
        Float:frontX = x + DROP_DISTANCE * floatsin(-angle, degrees),
        Float:frontY = y + DROP_DISTANCE * floatcos(-angle, degrees)
    ;

    new
        Float:reachX,
        Float:reachY,
        Float:reachZ,
        Float:restX,
        Float:restY,
        Float:restZ
    ;

    A3D_SweepModel(
        GUN_MODEL, x, y, handZ,
        frontX, frontY, handZ,
        rx, ry, rz,
        reachX, reachY, reachZ,
        .flags = A3D_COLLIDE_MAP | A3D_COLLIDE_STATIC
    );

    new const bool:rests = A3D_SweepModel(
        GUN_MODEL, reachX, reachY, handZ,
        reachX, reachY, handZ - DROP_DEPTH,
        rx, ry, rz,
        restX, restY, restZ,
        .flags = A3D_COLLIDE_MAP | A3D_COLLIDE_STATIC
    );

    if (!rests) {
        return INVALID_OBJECT_ID;
    }

    return CreateObject(GUN_MODEL, restX, restY, restZ, rx, ry, rz);
}
```

## Relacionado

- [A3D_SweepSphere](A3D_SweepSphere-es): Mueve una esfera a lo largo de un segmento y encuentra dónde toca algo por primera vez.
- [A3D_GetModelRestRotation](A3D_GetModelRestRotation-es): Encuentra cómo queda apoyado un modelo, tal como lo dibuja el juego, sobre un suelo plano cuando se deja allí con una rotación, como un arma acostada de lado que queda tendida a lo largo.
- [A3D_GetModelVisualBox](A3D_GetModelVisualBox-es): Encuentra la caja que contiene un modelo tal como lo dibuja el juego, alrededor de su posición.
