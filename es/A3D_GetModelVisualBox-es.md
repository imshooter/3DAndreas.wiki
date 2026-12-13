[English](A3D_GetModelVisualBox) | **Español** | [Português](A3D_GetModelVisualBox-pt-BR) | [Русский](A3D_GetModelVisualBox-ru)

Encuentra la caja que contiene un modelo tal como lo dibuja el juego, alrededor de su posición.

La caja contiene lo que dibuja el archivo del modelo, no la colisión, que puede ir mucho más allá. Las armas, que no tienen colisión, también tienen una.

```pawn
native bool:A3D_GetModelVisualBox(
    modelid,
    &Float:minX,
    &Float:minY,
    &Float:minZ,
    &Float:maxX,
    &Float:maxY,
    &Float:maxZ,
    Float:rx = 0.0,
    Float:ry = 0.0,
    Float:rz = 0.0
);
```

## Parámetros

| Parámetro | Descripción |
| --- | --- |
| `modelid` | Modelo que se lee, incluidos los modelos personalizados. |
| `&Float:minX` | Esquina más baja en el eje X. |
| `&Float:minY` | Esquina más baja en el eje Y. |
| `&Float:minZ` | Esquina más baja en el eje Z. |
| `&Float:maxX` | Esquina más alta en el eje X. |
| `&Float:maxY` | Esquina más alta en el eje Y. |
| `&Float:maxZ` | Esquina más alta en el eje Z. |
| `Float:rx` | Rotación del modelo en el eje X. Por defecto, `0.0`. |
| `Float:ry` | Rotación del modelo en el eje Y. Por defecto, `0.0`. |
| `Float:rz` | Rotación del modelo en el eje Z. Por defecto, `0.0`. |

## Devuelve

- `true` si se escribió la caja.
- `false` si la base de datos no sabe cómo se dibuja el modelo o si la rotación no es finita.

## Observaciones

La caja sale de la envolvente convexa de lo que dibuja el archivo .dff del modelo, que `world.db` guarda a partir de la versión 3, sin las partes dañadas y sin el fogonazo de las armas.

Con una rotación, la caja se ajusta al modelo dibujado ya girado. En cambio, [A3D_GetModelBoundingBox](A3D_GetModelBoundingBox-es) gira la caja de la colisión, y esa caja crece con cada ángulo. `minZ` es cuánto baja el modelo por debajo de su posición: un objeto colocado `-minZ` por encima de un suelo queda apoyado en él, de pie o acostado.

La caja de colisión de un modelo suele ir más allá de lo que dibuja. Colocada por ella, una palmera en maceta del juego flota un metro sobre el suelo y el pie de un televisor desaparece bajo él. Colocado por esta caja, cada uno queda sobre el suelo. Los modelos personalizados añadidos con `AddSimpleModel` leen su dibujo de su propio archivo .dff la primera vez que una native los pide. Una base de datos de una versión anterior no tiene el dibujo de los modelos del juego, y la native devuelve `false` para ellos.

## Ejemplo

Deja un arma de lado en el suelo bajo un punto.

```pawn
stock LayWeapon(modelid, Float:x, Float:y, Float:groundZ) {
    new
        Float:minX,
        Float:minY,
        Float:minZ,
        Float:maxX,
        Float:maxY,
        Float:maxZ
    ;

    if (!A3D_GetModelVisualBox(modelid, minX, minY, minZ, maxX, maxY, maxZ, 90.0, 0.0, 0.0)) {
        return INVALID_OBJECT_ID;
    }

    return CreateObject(modelid, x, y, groundZ - minZ, 90.0, 0.0, 0.0);
}
```

## Relacionado

- [A3D_GetModelRestRotation](A3D_GetModelRestRotation-es): Encuentra cómo queda apoyado un modelo, tal como lo dibuja el juego, sobre un suelo plano cuando se deja allí con una rotación, como un arma acostada de lado que queda tendida a lo largo.
- [A3D_SweepModel](A3D_SweepModel-es): Mueve un modelo, tal como lo dibuja el juego, a lo largo de un segmento y encuentra dónde toca algo por primera vez, como un objeto que se baja hasta que queda apoyado en una mesa o en el suelo.
- [A3D_GetModelBoundingBox](A3D_GetModelBoundingBox-es): Encuentra la caja que contiene un modelo, alrededor de su posición.
