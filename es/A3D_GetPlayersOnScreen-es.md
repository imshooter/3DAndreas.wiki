[English](A3D_GetPlayersOnScreen) | **Español** | [Português](A3D_GetPlayersOnScreen-pt-BR) | [Русский](A3D_GetPlayersOnScreen-ru)

Encuentra los jugadores en la pantalla de un jugador, primero los más cercanos, en el mismo mundo virtual e interior.

Un jugador se mide a la altura del pecho.

```pawn
native A3D_GetPlayersOnScreen(
    playerid,
    players[],
    size = sizeof (players),
    bool:sight = false,
    Float:range = 300.0
);
```

## Parámetros

| Parámetro | Descripción | Por defecto |
| --- | --- | --- |
| `playerid` | Jugador dueño de la pantalla. |  |
| `players[]` | Los jugadores encontrados. |  |
| `size` | Espacio en `players`. | `sizeof (players)` |
| `bool:sight` | Si la cámara tiene que verlos, con el mapa y los objetos estáticos en medio. | `false` |
| `Float:range` | Hasta qué distancia de la cámara buscar. | `300.0` |

## Devuelve

- La cantidad de jugadores escritos.

## Observaciones

Un jugador aparece cuando su pecho está en la pantalla, a menos de `range` de la cámara, en el mismo mundo virtual e interior. El que mira queda fuera, igual que los jugadores que no aparecieron, que están muertos o que están en modo espectador. Con `sight`, también quedan fuera los jugadores tapados por el mapa o por un objeto estático. Los jugadores se escriben de más cercano a más lejano de la cámara.

## Ejemplo

Muestra en el radar de un jugador, y solo en el suyo, a los enemigos que ve.

```pawn
stock SpotEnemies(playerid) {
    new
        players[MAX_PLAYERS],
        count = A3D_GetPlayersOnScreen(playerid, players, .sight = true, .range = 150.0)
    ;

    for (new i; i != count; ++i) {
        if (GetPlayerTeam(players[i]) == GetPlayerTeam(playerid)) {
            continue;
        }

        SetPlayerMarkerForPlayer(playerid, players[i], 0xFF0000FF);
    }
}
```

## Relacionado

- [A3D_GetVehiclesOnScreen](A3D_GetVehiclesOnScreen-es): Encuentra los vehículos en la pantalla de un jugador, primero los más cercanos, en el mismo mundo virtual e interior, sin contar aquel en el que va.
- [A3D_GetActorsOnScreen](A3D_GetActorsOnScreen-es): Encuentra los actores en la pantalla de un jugador, primero los más cercanos, en el mismo mundo virtual.
- [A3D_GetPlayersInCone](A3D_GetPlayersInCone-es): Encuentra los jugadores dentro de un cono, como la vista de un guardia o la dispersión de una escopeta, primero los más cercanos.
