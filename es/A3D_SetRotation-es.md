[English](A3D_SetRotation) | **Español** | [Português](A3D_SetRotation-pt-BR) | [Русский](A3D_SetRotation-ru)

Gira un objeto con física a una rotación nueva al instante.

Los objetos con física que descansan sobre él se despiertan y caen.

```pawn
native bool:A3D_SetRotation(Physic:physicid, Float:rx, Float:ry, Float:rz);
```

## Parámetros

| Parámetro | Descripción |
| --- | --- |
| `Physic:physicid` | Objeto con física que se gira. |
| `Float:rx` | Rotación en el eje X. |
| `Float:ry` | Rotación en el eje Y. |
| `Float:rz` | Rotación en el eje Z. |

## Devuelve

- `true` si se giró.
- `false` si `physicid` no es un objeto con física.

## Observaciones

La rotación es la de `SetObjectRot`, en grados. El objeto gira al instante y los jugadores lo ven girado al instante. El giro se conserva y un objeto móvil se despierta.

## Ejemplo

Vuelve a poner de pie una caja caída.

```pawn
stock StandUp(Physic:crate) {
    new
        Float:rx,
        Float:ry,
        Float:rz
    ;

    A3D_GetRotation(crate, rx, ry, rz);
    A3D_SetRotation(crate, 0.0, 0.0, rz);
}
```

## Relacionado

- [A3D_GetRotation](A3D_GetRotation-es): La rotación de un objeto con física, como rotación de objeto.
- [A3D_SetPosition](A3D_SetPosition-es): Lleva un objeto con física a un lugar nuevo al instante.
- [A3D_GetSurfaceRotation](A3D_GetSurfaceRotation-es): Encuentra la rotación que apoya un objeto sobre una superficie, como una caja en una pendiente.
