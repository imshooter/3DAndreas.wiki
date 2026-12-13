[English](A3D_RayCastNormal) | **Español** | [Português](A3D_RayCastNormal-pt-BR) | [Русский](A3D_RayCastNormal-ru)

Encuentra lo primero que toca un segmento y la dirección hacia la que mira su superficie en ese punto.

La normal apunta hacia el inicio del segmento. Un suelo plano da `0.0`, `0.0`, `1.0`.

```pawn
native bool:A3D_RayCastNormal(
    Float:startX,
    Float:startY,
    Float:startZ,
    Float:endX,
    Float:endY,
    Float:endZ,
    &Float:x,
    &Float:y,
    &Float:z,
    &Float:normalX,
    &Float:normalY,
    &Float:normalZ,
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
| `&Float:normalX` | Normal de la superficie en el eje X. |  |
| `&Float:normalY` | Normal en el eje Y. |  |
| `&Float:normalZ` | Normal en el eje Z. |  |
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

La normal mide un metro y mira hacia el inicio del segmento, sea cual sea el lado de la cara que se tocó. Un suelo da `0.0`, `0.0`, `1.0` y una pared, una normal sin componente Z. El agua da `0.0`, `0.0`, `1.0`, o `-1.0` para un rayo que sube hacia ella.

Todo lo demás funciona como en [A3D_RayCast](A3D_RayCast-es).

## Ejemplo

Dice si el suelo bajo un jugador es demasiado empinado para estar de pie.

```pawn
stock bool:IsOnSteepGround(playerid) {
    new
        Float:x,
        Float:y,
        Float:z,
        Float:hitX,
        Float:hitY,
        Float:hitZ,
        Float:normalX,
        Float:normalY,
        Float:normalZ
    ;

    GetPlayerPos(playerid, x, y, z);

    if (!A3D_RayCastNormal(
        x,
        y,
        z,

        x,
        y,
        z - 3.0,

        hitX,
        hitY,
        hitZ,

        normalX,
        normalY,
        normalZ,

        .flags = A3D_COLLIDE_MAP
    )) {
        return false;
    }

    return normalZ < 0.7;
}
```

## Relacionado

- [A3D_RayCast](A3D_RayCast-es): Encuentra lo primero que toca un segmento entre dos puntos.
- [A3D_GetSurfaceRotation](A3D_GetSurfaceRotation-es): Encuentra la rotación que apoya un objeto sobre una superficie, como una caja en una pendiente.
- [A3D_GetReflection](A3D_GetReflection-es): Encuentra la dirección que toma algo después de rebotar en una superficie, como una bala que rebota.
