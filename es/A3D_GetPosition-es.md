[English](A3D_GetPosition) | **Español** | [Português](A3D_GetPosition-pt-BR) | [Русский](A3D_GetPosition-ru)

La posición de un objeto con física.

```pawn
native bool:A3D_GetPosition(Physic:physicid, &Float:x, &Float:y, &Float:z);
```

## Parámetros

| Parámetro | Descripción |
| --- | --- |
| `Physic:physicid` | Objeto con física que se lee. |
| `&Float:x` | Posición en el eje X. |
| `&Float:y` | Posición en el eje Y. |
| `&Float:z` | Posición en el eje Z. |

## Devuelve

- `true` si se escribió la posición.
- `false` si `physicid` no es un objeto con física.

## Observaciones

La posición de una esfera o de una caja es su centro. La posición de un objeto con forma de modelo es el origen del modelo, el mismo lugar donde se crearía un objeto de ese modelo.

## Ejemplo

```pawn
stock Float:GetObjectDistance(playerid, Physic:physicid) {
    new
        Float:x,
        Float:y,
        Float:z
    ;

    if (!A3D_GetPosition(physicid, x, y, z)) {
        return -1.0;
    }

    return GetPlayerDistanceFromPoint(playerid, x, y, z);
}
```

## Relacionado

- [A3D_SetPosition](A3D_SetPosition-es): Lleva un objeto con física a un lugar nuevo al instante.
- [A3D_GetRotation](A3D_GetRotation-es): La rotación de un objeto con física, como rotación de objeto.
- [A3D_GetVelocity](A3D_GetVelocity-es): La velocidad de un objeto con física móvil.
