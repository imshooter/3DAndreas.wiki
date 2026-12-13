[English](A3D_GetModelBoundingSphere) | **Español** | [Português](A3D_GetModelBoundingSphere-pt-BR) | [Русский](A3D_GetModelBoundingSphere-ru)

Encuentra la esfera que contiene un modelo, alrededor de su posición.

```pawn
native bool:A3D_GetModelBoundingSphere(modelid, &Float:x, &Float:y, &Float:z, &Float:radius);
```

## Parámetros

| Parámetro | Descripción |
| --- | --- |
| `modelid` | Modelo que se lee. |
| `&Float:x` | Centro en el eje X. |
| `&Float:y` | Centro en el eje Y. |
| `&Float:z` | Centro en el eje Z. |
| `&Float:radius` | Radio de la esfera. |

## Devuelve

- `true` si se escribió la esfera.
- `false` si la base de datos no conoce el modelo.

## Observaciones

El centro es un desplazamiento desde el origen del modelo, como en [A3D_GetModelBoundingBox](A3D_GetModelBoundingBox-es). La esfera contiene todo el modelo, así que para un modelo redondo su radio sirve para [A3D_CreateSphere](A3D_CreateSphere-es).

## Ejemplo

```pawn
stock Physic:CreateModelSphere(modelid, Float:x, Float:y, Float:z, Float:mass) {
    new
        Float:centreX,
        Float:centreY,
        Float:centreZ,
        Float:radius
    ;

    if (!A3D_GetModelBoundingSphere(modelid, centreX, centreY, centreZ, radius)) {
        return INVALID_PHYSIC_ID;
    }

    return A3D_CreateSphere(modelid, radius, x, y, z, mass);
}
```

## Relacionado

- [A3D_GetModelBoundingBox](A3D_GetModelBoundingBox-es): Encuentra la caja que contiene un modelo, alrededor de su posición.
- [A3D_CreateSphere](A3D_CreateSphere-es): Crea un objeto con física móvil con forma de esfera.
