[English](A3D_IsPointOnScreen) | **Español** | [Português](A3D_IsPointOnScreen-pt-BR) | [Русский](A3D_IsPointOnScreen-ru)

Si un punto aparece en la pantalla de un jugador.

```pawn
native bool:A3D_IsPointOnScreen(playerid, Float:x, Float:y, Float:z, bool:sight = false);
```

## Parámetros

| Parámetro | Descripción | Por defecto |
| --- | --- | --- |
| `playerid` | Jugador dueño de la pantalla. |  |
| `Float:x` | Punto en el eje X. |  |
| `Float:y` | Punto en el eje Y. |  |
| `Float:z` | Punto en el eje Z. |  |
| `bool:sight` | Si la cámara tiene que verlo, con el mapa y los objetos estáticos en medio. | `false` |

## Devuelve

- `true` si el punto aparece.
- `false` si no aparece o si el jugador todavía no envió una cámara.

## Observaciones

El punto aparece cuando está delante de la cámara y dentro de las 640 por 448 unidades de la pantalla. Con `sight`, la línea de la cámara al punto también tiene que estar libre del mapa y de los objetos estáticos, en el mundo virtual del jugador.

## Ejemplo

Recompensa a un jugador que divisa un paquete escondido.

```pawn
stock CheckPackage(playerid, Float:x, Float:y, Float:z) {
    if (GetPlayerDistanceFromPoint(playerid, x, y, z) > 30.0) {
        return;
    }

    if (!A3D_IsPointOnScreen(playerid, x, y, z, true)) {
        return;
    }

    SendClientMessage(playerid, -1, "You spotted a package.");
}
```

## Relacionado

- [A3D_WorldToScreen](A3D_WorldToScreen-es): Encuentra dónde aparece un punto del mundo en la pantalla de un jugador.
- [A3D_IsLineOfSight](A3D_IsLineOfSight-es): Si no hay nada entre dos puntos.
