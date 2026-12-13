[English](A3D_RestoreBuilding) | **Español** | [Português](A3D_RestoreBuilding-pt-BR) | [Русский](A3D_RestoreBuilding-ru)

Devuelve los objetos del mapa quitados con `A3D_RemoveBuilding`.

Restaurar deshace lo que quitaron todos los scripts. Restaurar para todos los mundos deshace todo lo quitado de un objeto del mapa. Un objeto del mapa quitado para todos los mundos solo vuelve cuando se restaura para todos los mundos.

```pawn
native A3D_RestoreBuilding(
    modelid,
    Float:x,
    Float:y,
    Float:z,
    Float:radius,
    worldid = -1,
    interiorid = -1
);
```

## Parámetros

| Parámetro | Descripción | Por defecto |
| --- | --- | --- |
| `modelid` | Modelo que se devuelve, o `-1` para todos los modelos. |  |
| `Float:x` | Centro en el eje X. |  |
| `Float:y` | Centro en el eje Y. |  |
| `Float:z` | Centro en el eje Z. |  |
| `Float:radius` | Distancia del centro a la posición de los objetos del mapa. |  |
| `worldid` | Mundo virtual en el que vuelven, o `-1` para todos los mundos. | `-1` |
| `interiorid` | Interior IPL de las colocaciones, o `-1` para todos los interiores. | `-1` |

## Devuelve

- La cantidad de objetos del mapa devueltos.

## Observaciones

- Restaurar para todos los mundos, `-1`, deshace todo lo quitado de los objetos del mapa encontrados, tanto para todos los mundos como para mundos sueltos.
- Restaurar para un mundo deshace solo lo quitado en ese mundo. Un objeto del mapa quitado para todos los mundos sigue quitado hasta que se restaura para todos los mundos.

Los objetos con física alrededor de un objeto del mapa restaurado se despiertan, así que vuelven a toparse con él.

El juego no tiene forma de devolverle un edificio a un jugador, que lo ve quitado hasta que se reconecta. Restaurar sirve para lo quitado solo para la física, o para un mundo virtual en el que nadie volverá a ver el edificio.

## Ejemplo

Abre una pared de un mundo para un evento y la cierra cuando el evento termina.

```pawn
#define EVENT_WORLD (7)

stock StartEvent() {
    A3D_RemoveBuilding(-1, 1700.0, -2500.0, 13.0, 5.0, EVENT_WORLD);
}

stock EndEvent() {
    A3D_RestoreBuilding(-1, 1700.0, -2500.0, 13.0, 5.0, EVENT_WORLD);
}
```

## Relacionado

- [A3D_RemoveBuilding](A3D_RemoveBuilding-es): Quita los objetos del mapa de un modelo alrededor de un punto, como `RemoveBuildingForPlayer` hace con lo que ven los jugadores.
