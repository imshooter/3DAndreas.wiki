[English](A3D_OverlapModel) | **Español** | [Português](A3D_OverlapModel-pt-BR) | [Русский](A3D_OverlapModel-ru)

Encuentra todo lo que solaparía un modelo en una posición, como antes de colocar un objeto.

El modelo cuenta como la forma con la que se mueve: la que le da `models.json`, o la envolvente convexa de su colisión, que tapa los huecos de un modelo hueco.

```pawn
native A3D_OverlapModel(
    modelid,
    Float:x,
    Float:y,
    Float:z,
    Float:rx,
    Float:ry,
    Float:rz,
    A3D_HIT:types[],
    hitids[],
    size = sizeof (hitids),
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
| `Float:rx` | Rotación en el eje X. |  |
| `Float:ry` | Rotación en el eje Y. |  |
| `Float:rz` | Rotación en el eje Z. |  |
| `A3D_HIT:types[]` | Qué es cada cosa encontrada. |  |
| `hitids[]` | Cuál es cada cosa encontrada, como el `hitid` de `A3D_RayCast`. |  |
| `size` | Espacio en cada array. | `sizeof (hitids)` |
| `worldid` | Mundo virtual en el que buscar, o `-1` para todos los mundos. | `-1` |
| `A3D_COLLIDE:flags` | Lo que se puede encontrar. | `A3D_COLLIDE_ALL` |
| `interiorid` | Interior al que se aplica, o `-1` para todos los interiores. | `-1` |

## Devuelve

- La cantidad de cosas escritas.
- `0` si el modelo no tiene colisión ni forma en `models.json`.

## Observaciones

El modelo cuenta como la envolvente convexa con la que se mueve, que rellena sus huecos. Una silla cuenta como el bloque que rodea sus patas, su asiento y su respaldo. La respuesta es exacta para modelos macizos y generosa para los huecos.

## Ejemplo

Lista lo que tocaría un mueble.

```pawn
stock ListObstacles(playerid, modelid, Float:x, Float:y, Float:z, Float:angle) {
    new
        A3D_HIT:types[8],
        hitids[8]
    ;

    new const
        count = A3D_OverlapModel(
            modelid,

            x,
            y,
            z,

            0.0,
            0.0,
            angle,

            types,
            hitids,

            .flags = A3D_COLLIDE_ALL & ~A3D_COLLIDE_MAP
        )
    ;

    for (new i; i != count; ++i) {
        SendClientMessage(playerid, -1, "In the way: type %i, id %i.", _:types[i], hitids[i]);
    }
}
```

## Relacionado

- [A3D_IsModelColliding](A3D_IsModelColliding-es): Si un modelo tocaría algo en una posición.
- [A3D_OverlapBox](A3D_OverlapBox-es): Encuentra todo lo que solapa una caja, como el espacio que necesita un vehículo o un objeto.
- [A3D_CreateStaticObject](A3D_CreateStaticObject-es): Crea un objeto con física que nunca se mueve, con la forma de la colisión de un modelo.
