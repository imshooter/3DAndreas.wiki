[English](A3D_GetModelRestRotation) | **Español** | [Português](A3D_GetModelRestRotation-pt-BR) | [Русский](A3D_GetModelRestRotation-ru)

Encuentra cómo queda apoyado un modelo, tal como lo dibuja el juego, sobre un suelo plano cuando se deja allí con una rotación, como un arma acostada de lado que queda tendida a lo largo.

```pawn
native bool:A3D_GetModelRestRotation(
    modelid,
    Float:rx,
    Float:ry,
    Float:rz,
    &Float:restX,
    &Float:restY,
    &Float:restZ
);
```

## Parámetros

| Parámetro | Descripción |
| --- | --- |
| `modelid` | Modelo que se deja, incluidos los modelos personalizados. |
| `Float:rx` | Rotación con la que se deja, en el eje X. |
| `Float:ry` | Rotación en el eje Y. |
| `Float:rz` | Rotación en el eje Z. |
| `&Float:restX` | Rotación con la que queda apoyado, en el eje X. |
| `&Float:restY` | Rotación en el eje Y. |
| `&Float:restZ` | Rotación en el eje Z. |

## Devuelve

- `true` si se escribió la rotación.
- `false` si la base de datos no sabe cómo se dibuja el modelo o si la rotación no es finita.

## Observaciones

Una rotación elige sobre qué lado queda un modelo, pero ningún modelo del juego está dibujado del todo recto. Un arma acostada de lado con un cuarto de vuelta en el eje X queda apoyada en la punta del cañón, con la culata en el aire. Esta native lleva la rotación al reposo. Para eso mira la envolvente convexa del modelo dibujado y se queda con las caras sobre las que puede apoyarse, es decir, las que tienen su centro de masa encima. De ellas, toma la cara más cercana a la parte de abajo del modelo girado y la pone horizontal con la menor rotación posible. La AK-47 dejada así gira 7 grados y pasa de 13 a 5 centímetros de altura.

El lado sobre el que queda el modelo y la dirección a la que mira se mantienen, y un modelo con base plana, como una caja, conserva su rotación. Un modelo sin volumen, como un cartel plano, conserva la rotación que recibe. El reposo es para suelo plano. En una pendiente, combínalo con la inclinación del suelo de [A3D_GetSurfaceRotation](A3D_GetSurfaceRotation-es) mediante [A3D_GetOffsetRotation](A3D_GetOffsetRotation-es). Tarda de 0,5 a 1 microsegundo.

## Ejemplo

Deja un arma en el suelo bajo un punto, tendida a lo largo.

```pawn
stock LayGun(modelid, Float:x, Float:y, Float:groundZ, Float:angle) {
    new
        Float:rx,
        Float:ry,
        Float:rz,
        Float:minX,
        Float:minY,
        Float:minZ,
        Float:maxX,
        Float:maxY,
        Float:maxZ
    ;

    if (!A3D_GetModelRestRotation(modelid, 90.0, 0.0, angle, rx, ry, rz)) {
        return INVALID_OBJECT_ID;
    }

    A3D_GetModelVisualBox(modelid, minX, minY, minZ, maxX, maxY, maxZ, rx, ry, rz);

    return CreateObject(modelid, x, y, groundZ - minZ, rx, ry, rz);
}
```

## Relacionado

- [A3D_GetModelVisualBox](A3D_GetModelVisualBox-es): Encuentra la caja que contiene un modelo tal como lo dibuja el juego, alrededor de su posición.
- [A3D_SweepModel](A3D_SweepModel-es): Mueve un modelo, tal como lo dibuja el juego, a lo largo de un segmento y encuentra dónde toca algo por primera vez, como un objeto que se baja hasta que queda apoyado en una mesa o en el suelo.
- [A3D_GetSurfaceRotation](A3D_GetSurfaceRotation-es): Encuentra la rotación que apoya un objeto sobre una superficie, como una caja en una pendiente.
