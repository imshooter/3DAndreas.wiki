[English](A3D_SetSyncError) | **Español** | [Português](A3D_SetSyncError-pt-BR) | [Русский](A3D_SetSyncError-ru)

Fija cuánto puede alejarse del cuerpo el objeto que ven los jugadores antes de enviar un nuevo movimiento.

También limita la rotación: el objeto puede girarse respecto al cuerpo hasta el ángulo que mueve su extremo esa distancia. Los objetos pequeños que deben verse exactos, como las bolas de billar, necesitan un valor pequeño. Cada actualización enviada cuesta un paquete por cada jugador que ve el objeto.

```pawn
native bool:A3D_SetSyncError(Physic:physicid, Float:error);
```

## Parámetros

| Parámetro | Descripción |
| --- | --- |
| `Physic:physicid` | Objeto con física que se cambia. |
| `Float:error` | Distancia en metros. Empieza en `3dandreas.sync_error`. |

## Devuelve

- `true` si se fijó la distancia.
- `false` si `physicid` no es un objeto con física móvil o si `error` no es positivo.

## Observaciones

El componente calcula dónde ven los jugadores cada objeto a partir del último movimiento que envió. Se envía un nuevo movimiento cuando ese lugar se aleja del cuerpo más que esta distancia, cuando la rotación del objeto desplaza su extremo más que esta distancia, o cuando el último movimiento terminó y el cuerpo todavía se mueve. Un objeto que se duerme se desliza hasta donde reposa en una décima de segundo. El valor por defecto, `3dandreas.sync_error`, es `0.1` metros, que sirve para objetos que un jugador no mira de cerca. Las pelotas de [models.json](Model-Settings-es) usan `0.03`, y una bola de billar necesita cerca de `0.02`.

Cada actualización llega a cada jugador que ve el objeto, y un error pequeño envía actualizaciones más a menudo. [A3D_GetStats](A3D_GetStats-es) las cuenta. Consulta [Objetos con física](Physics-Objects-es).

## Ejemplo

```pawn
stock Physic:CreateCueBall(Float:x, Float:y, Float:z) {
    new const
        Physic:ball = A3D_CreateSphere(3003, 0.04, x, y, z, 0.17)
    ;

    A3D_SetSyncError(ball, 0.02);

    return ball;
}
```

## Relacionado

- [A3D_GetStats](A3D_GetStats-es): Lo que ha hecho el componente desde que arrancó el servidor.
- [A3D_AttachDynamicObject](A3D_AttachDynamicObject-es): Muestra un objeto con física móvil con un objeto del streamer en lugar de un objeto global.
