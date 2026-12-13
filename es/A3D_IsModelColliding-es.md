[English](A3D_IsModelColliding) | **Español** | [Português](A3D_IsModelColliding-pt-BR) | [Русский](A3D_IsModelColliding-ru)

Si un modelo tocaría algo en una posición.

Se detiene en lo primero que encuentra, así que es más barata que `A3D_OverlapModel`. El modelo cuenta como la forma con la que se mueve, como en `A3D_OverlapModel`.

```pawn
native bool:A3D_IsModelColliding(
    modelid,
    Float:x,
    Float:y,
    Float:z,
    Float:rx = 0.0,
    Float:ry = 0.0,
    Float:rz = 0.0,
    worldid = -1,
    A3D_COLLIDE:flags = A3D_COLLIDE_ALL,
    interiorid = -1
);
```

## Parámetros

| Parámetro | Descripción | Por defecto |
| --- | --- | --- |
| `modelid` | Modelo que se coloca. |  |
| `Float:x` | Posición en el eje X. |  |
| `Float:y` | Posición en el eje Y. |  |
| `Float:z` | Posición en el eje Z. |  |
| `Float:rx` | Rotación en el eje X. | `0.0` |
| `Float:ry` | Rotación en el eje Y. | `0.0` |
| `Float:rz` | Rotación en el eje Z. | `0.0` |
| `worldid` | Mundo virtual en el que buscar, o `-1` para todos los mundos. | `-1` |
| `A3D_COLLIDE:flags` | Lo que se puede tocar. | `A3D_COLLIDE_ALL` |
| `interiorid` | Interior al que se aplica, o `-1` para todos los interiores. | `-1` |

## Devuelve

- `true` si tocaría algo.
- `false` si el lugar está libre, o si el modelo no tiene colisión ni forma en `models.json`.

## Observaciones

El modelo cuenta como su envolvente convexa, como en [A3D_OverlapModel](A3D_OverlapModel-es). Un modelo apoyado en el suelo lo toca, así que levántalo unos centímetros o deja `A3D_COLLIDE_MAP` fuera de los flags.

La respuesta llega con lo primero que encuentra, lo que la convierte en la prueba barata antes de colocar algo. Una prueba cuesta cerca de dos microsegundos.

## Ejemplo

Impide colocar un mueble dentro de otro mueble o de un vehículo.

```pawn
stock bool:CanPlaceFurniture(modelid, Float:x, Float:y, Float:z, Float:angle, worldid) {
    return !A3D_IsModelColliding(
        modelid,

        x,
        y,
        z + 0.02,

        0.0,
        0.0,
        angle,

        worldid,
        A3D_COLLIDE_STATIC | A3D_COLLIDE_VEHICLES | A3D_COLLIDE_OBJECTS
    );
}
```

## Relacionado

- [A3D_OverlapModel](A3D_OverlapModel-es): Encuentra todo lo que solaparía un modelo en una posición, como antes de colocar un objeto.
- [A3D_FindRandomPoint](A3D_FindRandomPoint-es): Encuentra un lugar aleatorio en el suelo alrededor de un punto donde quepa algo, como un spawn o un ítem tirado.
- [A3D_CreateStaticObject](A3D_CreateStaticObject-es): Crea un objeto con física que nunca se mueve, con la forma de la colisión de un modelo.
