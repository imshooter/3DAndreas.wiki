[English](A3D_WalkRayCast) | **Español** | [Português](A3D_WalkRayCast-pt-BR) | [Русский](A3D_WalkRayCast-ru)

Encuentra dónde detiene una pared, un edificio, un borde o el agua una caminata en línea recta entre dos puntos.

La caminata sigue el suelo, subiendo y bajando pendientes y escaleras. Si el inicio está fuera de la malla, se detiene donde empieza.

```pawn
native bool:A3D_WalkRayCast(
    Float:fromX,
    Float:fromY,
    Float:fromZ,
    Float:toX,
    Float:toY,
    Float:toZ,
    &Float:x = 0.0,
    &Float:y = 0.0,
    &Float:z = 0.0
);
```

## Parámetros

| Parámetro | Descripción | Por defecto |
| --- | --- | --- |
| `Float:fromX` | Inicio en el eje X. |  |
| `Float:fromY` | Inicio en el eje Y. |  |
| `Float:fromZ` | Inicio en el eje Z. |  |
| `Float:toX` | Final en el eje X. |  |
| `Float:toY` | Final en el eje Y. |  |
| `Float:toZ` | Final en el eje Z. |  |
| `&Float:x` | Dónde se detiene la caminata, en el eje X. | `0.0` |
| `&Float:y` | Dónde se detiene la caminata, en el eje Y. | `0.0` |
| `&Float:z` | Dónde se detiene la caminata, en el eje Z. | `0.0` |

## Devuelve

- `true` si la caminata se detiene.
- `false` si el camino está libre.

## Observaciones

A diferencia de [A3D_IsLineOfSight](A3D_IsLineOfSight-es), la caminata sigue el suelo. Una pared, una valla, un escalón de más de 45 centímetros, una caída o agua profunda la detienen, y un hueco bajo una valla o una ventana no la deja pasar. Solo importa dónde queda el final sobre el suelo, no su altura.

## Ejemplo

Si un jugador puede correr hasta otro en línea recta.

```pawn
stock bool:CanRunStraightTo(playerid, targetid) {
    new
        Float:x,
        Float:y,
        Float:z,
        Float:targetX,
        Float:targetY,
        Float:targetZ
    ;

    GetPlayerPos(playerid, x, y, z);
    GetPlayerPos(targetid, targetX, targetY, targetZ);

    return !A3D_WalkRayCast(x, y, z, targetX, targetY, targetZ);
}
```

## Relacionado

- [A3D_IsLineOfSight](A3D_IsLineOfSight-es): Si no hay nada entre dos puntos.
- [A3D_GetNearestWalkPoint](A3D_GetNearestWalkPoint-es): Encuentra el punto más cercano de la malla de navegación, donde puede estar de pie un peatón.
