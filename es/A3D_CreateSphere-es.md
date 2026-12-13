[English](A3D_CreateSphere) | **Español** | [Português](A3D_CreateSphere-pt-BR) | [Русский](A3D_CreateSphere-ru)

Crea un objeto con física móvil con forma de esfera.

```pawn
native Physic:A3D_CreateSphere(
    modelid,
    Float:radius,
    Float:x,
    Float:y,
    Float:z,
    Float:mass = 1.0,
    worldid = -1,
    interiorid = -1
);
```

## Parámetros

| Parámetro | Descripción | Por defecto |
| --- | --- | --- |
| `modelid` | Modelo que se muestra, o `-1` para ninguno. |  |
| `Float:radius` | Radio de la esfera. |  |
| `Float:x` | Posición en el eje X. |  |
| `Float:y` | Posición en el eje Y. |  |
| `Float:z` | Posición en el eje Z. |  |
| `Float:mass` | Masa en kilogramos. | `1.0` |
| `worldid` | Mundo virtual en el que choca, o `-1` para todos los mundos. | `-1` |
| `interiorid` | Interior al que pertenece, o `-1` para todos los interiores. | `-1` |

## Devuelve

- El objeto con física.
- `INVALID_PHYSIC_ID` si el radio no es positivo o si el mundo está lleno.

## Observaciones

Una esfera es el cuerpo más barato y el único que rueda sin tambalearse. Sirve para pelotas, piedras y cualquier cosa redonda. El modelo solo decide lo que ven los jugadores, así que su tamaño debería coincidir con el radio. [A3D_GetModelBoundingSphere](A3D_GetModelBoundingSphere-es) da el radio de un modelo.

Con el modelo `-1` no se muestra nada. Esa esfera igual se mueve, choca y llama a sus callbacks, lo que la convierte en una sonda o en el cuerpo de un objeto del streamer dado con [A3D_AttachDynamicObject](A3D_AttachDynamicObject-es).

La superficie de una esfera es `0`, la superficie `DEFAULT`. Todo lo demás funciona como en [A3D_CreateObject](A3D_CreateObject-es).

## Ejemplo

Lanza una pelota de playa hacia donde mira la cámara del jugador.

```pawn
stock Physic:ThrowBeachBall(playerid) {
    new
        Float:x,
        Float:y,
        Float:z,
        Float:frontX,
        Float:frontY,
        Float:frontZ,
        Physic:ball
    ;

    GetPlayerPos(playerid, x, y, z);
    GetPlayerCameraFrontVector(playerid, frontX, frontY, frontZ);
    ball = A3D_CreateSphere(
        1598,
        0.3,

        x + frontX,
        y + frontY,
        z + 0.6,

        0.5,
        GetPlayerVirtualWorld(playerid)
    );

    if (ball == INVALID_PHYSIC_ID) {
        return INVALID_PHYSIC_ID;
    }

    A3D_SetBounce(ball, 0.8);
    A3D_SetVelocity(ball, frontX * 12.0, frontY * 12.0, frontZ * 12.0 + 2.0);

    return ball;
}
```

## Relacionado

- [A3D_CreateObject](A3D_CreateObject-es): Crea un objeto con física móvil con la forma de la colisión de un modelo, o como lo describe `models.json`.
- [A3D_CreateBox](A3D_CreateBox-es): Crea un objeto con física móvil con forma de caja.
- [A3D_GetModelBoundingSphere](A3D_GetModelBoundingSphere-es): Encuentra la esfera que contiene un modelo, alrededor de su posición.
- [A3D_SetVelocity](A3D_SetVelocity-es): Fija la velocidad de un objeto con física móvil y lo despierta.
- [A3D_SetRollingFriction](A3D_SetRollingFriction-es): Frena un objeto con física móvil una cantidad constante, como una bola que rueda sobre un paño.
