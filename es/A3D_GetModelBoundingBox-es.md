[English](A3D_GetModelBoundingBox) | **Español** | [Português](A3D_GetModelBoundingBox-pt-BR) | [Русский](A3D_GetModelBoundingBox-ru)

Encuentra la caja que contiene un modelo, alrededor de su posición.

Los modelos sin colisión, como las plantas, siguen teniendo la caja que les da el juego.

```pawn
native bool:A3D_GetModelBoundingBox(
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
| `modelid` | Modelo que se lee. |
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
- `false` si la base de datos no conoce el modelo o si la rotación no es finita.

## Observaciones

Las esquinas son desplazamientos desde el origen del modelo, como si estuviera en `0.0`, `0.0`, `0.0`. Con una rotación, es la caja que contiene esa caja girada: el espacio que ocupa el modelo como objeto colocado con esa rotación. `minZ` es cuánto baja el modelo por debajo de su origen, que es lo que necesita un script para apoyarlo en el suelo.

La base de datos conoce todos los modelos del juego y los que añade SA-MP. Los modelos sin colisión, como la mayoría de las plantas, siguen teniendo la caja que les da el juego.

## Ejemplo

Apila un modelo encima de otro del mismo tipo.

```pawn
stock StackModel(modelid, Float:x, Float:y, Float:z) {
    new
        Float:minX,
        Float:minY,
        Float:minZ,
        Float:maxX,
        Float:maxY,
        Float:maxZ
    ;

    if (!A3D_GetModelBoundingBox(modelid, minX, minY, minZ, maxX, maxY, maxZ)) {
        return INVALID_OBJECT_ID;
    }

    return CreateObject(modelid, x, y, z + maxZ - minZ, 0.0, 0.0, 0.0);
}
```

## Relacionado

- [A3D_GetModelBoundingSphere](A3D_GetModelBoundingSphere-es): Encuentra la esfera que contiene un modelo, alrededor de su posición.
- [A3D_CreateBox](A3D_CreateBox-es): Crea un objeto con física móvil con forma de caja.
- [A3D_FindGround](A3D_FindGround-es): Encuentra el suelo bajo un punto.
