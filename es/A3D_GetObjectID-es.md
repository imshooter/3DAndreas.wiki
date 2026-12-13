[English](A3D_GetObjectID) | **Español** | [Português](A3D_GetObjectID-pt-BR) | [Русский](A3D_GetObjectID-ru)

El objeto global que muestra un objeto con física.

```pawn
native A3D_GetObjectID(Physic:physicid);
```

## Parámetros

| Parámetro | Descripción |
| --- | --- |
| `Physic:physicid` | Objeto con física que se lee. |

## Devuelve

- El objeto.
- `INVALID_OBJECT_ID` si no muestra ninguno o si `physicid` no es un objeto con física.

## Observaciones

Solo un objeto móvil creado con un modelo tiene objeto global. Los objetos estáticos, las zonas, los objetos creados con el modelo `-1` y los objetos pasados a un objeto del streamer devuelven `INVALID_OBJECT_ID`.

El componente mueve el objeto. Cambiar su material, su texto o su colisión con la cámara es seguro; moverlo no, porque la siguiente actualización lo devuelve a su sitio.

## Ejemplo

Evita que la cámara choque con las pelotas.

```pawn
stock Physic:CreateBall(Float:x, Float:y, Float:z) {
    new const
        Physic:ball = A3D_CreateSphere(1598, 0.3, x, y, z, 0.5)
    ;

    SetObjectNoCameraCol(A3D_GetObjectID(ball));

    return ball;
}
```

## Relacionado

- [A3D_AttachDynamicObject](A3D_AttachDynamicObject-es): Muestra un objeto con física móvil con un objeto del streamer en lugar de un objeto global.
- [A3D_CreateObject](A3D_CreateObject-es): Crea un objeto con física móvil con la forma de la colisión de un modelo, o como lo describe `models.json`.
