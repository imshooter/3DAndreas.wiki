[English](A3D_CreateExplosion) | **Español** | [Português](A3D_CreateExplosion-pt-BR) | [Русский](A3D_CreateExplosion-ru)

Aleja de un punto los objetos con física móviles que lo rodean.

El empujón vale `force` en el centro y se reduce hasta cero en `radius`. Los objetos detrás de una pared también se empujan.

```pawn
native A3D_CreateExplosion(
    Float:x,
    Float:y,
    Float:z,
    Float:radius,
    Float:force,
    worldid = -1,
    interiorid = -1
);
```

## Parámetros

| Parámetro | Descripción | Por defecto |
| --- | --- | --- |
| `Float:x` | Centro en el eje X. |  |
| `Float:y` | Centro en el eje Y. |  |
| `Float:z` | Centro en el eje Z. |  |
| `Float:radius` | Distancia que alcanza la explosión. |  |
| `Float:force` | Impulso en el centro, en kilogramos por metro por segundo. |  |
| `worldid` | Mundo virtual de la explosión, o `-1` para todos los mundos. | `-1` |
| `interiorid` | Interior al que pertenece, o `-1` para todos los interiores. | `-1` |

## Devuelve

- La cantidad de objetos empujados.

## Observaciones

Solo se empujan los objetos con física móviles, a lo largo de la línea que va del centro a su centro de masa. El empujón vale `force` en el centro y se reduce de forma pareja hasta cero en `radius`. Como cualquier impulso, mueve más un objeto ligero que uno pesado. Las paredes no protegen nada.

No muestra nada ni hiere a nadie. Llama a `CreateExplosion` para la explosión que los jugadores ven y sienten.

## Ejemplo

Una granada que también lanza los objetos que la rodean.

```pawn
stock Blast(Float:x, Float:y, Float:z, worldid) {
    CreateExplosion(x, y, z, 12, 6.0);
    A3D_CreateExplosion(x, y, z, 8.0, 300.0, worldid);
}
```

## Relacionado

- [A3D_ApplyImpulse](A3D_ApplyImpulse-es): Empuja un objeto con física móvil a través de su centro de masa.
- [A3D_OverlapSphere](A3D_OverlapSphere-es): Encuentra todo lo que solapa una esfera.
