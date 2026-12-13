[English](A3D_GetPlayerTarget) | **Español** | [Português](A3D_GetPlayerTarget-pt-BR) | [Русский](A3D_GetPlayerTarget-ru)

Encuentra a qué mira un jugador, desde su cámara.

Lee la última cámara que envió el cliente. El jugador y el vehículo en el que va nunca se tocan.

```pawn
native bool:A3D_GetPlayerTarget(
    playerid,
    &Float:x,
    &Float:y,
    &Float:z,
    &A3D_HIT:type = A3D_HIT_MAP,
    &hitid = 0,
    &material = 0,
    Float:range = 100.0,
    A3D_COLLIDE:flags = A3D_COLLIDE_ALL
);
```

## Parámetros

| Parámetro | Descripción | Por defecto |
| --- | --- | --- |
| `playerid` | Jugador que mira. |  |
| `&Float:x` | Punto mirado en el eje X. |  |
| `&Float:y` | Punto mirado en el eje Y. |  |
| `&Float:z` | Punto mirado en el eje Z. |  |
| `&A3D_HIT:type` | Lo que se mira. | `A3D_HIT_MAP` |
| `&hitid` | Modelo del objeto del mapa, o el objeto con física, objeto estático, jugador, vehículo o actor mirado. | `0` |
| `&material` | Superficie del juego mirada, consulta `A3D_GetMaterialName`. | `0` |
| `Float:range` | Hasta qué distancia mirar. | `100.0` |
| `A3D_COLLIDE:flags` | Lo que se puede mirar. | `A3D_COLLIDE_ALL` |

## Devuelve

- `true` si se mira algo dentro de `range`.
- `false` si no se mira nada, o si el jugador no está conectado o todavía no envió una cámara.

## Observaciones

El rayo sale de la cámara del jugador y sigue su dirección, tal como las envió el cliente por última vez. El jugador y el vehículo en el que va nunca se tocan, así que una cámara detrás del jugador mira más allá de él.

El cliente envía su cámara mientras va a pie. Los bots del componente de NPC no envían ninguna, y un jugador que acaba de aparecer puede no haber enviado una todavía. En ambos casos se devuelve `false`. [La pantalla](Screen-es) explica de dónde salen los datos de la cámara.

## Ejemplo

Empuja el objeto con física al que mira un jugador, si está cerca.

```pawn
public OnPlayerKeyStateChange(playerid, KEY:newkeys, KEY:oldkeys) {
    if (!(newkeys & KEY_YES)) {
        return 1;
    }

    new
        Float:x,
        Float:y,
        Float:z,
        A3D_HIT:type,
        hitid,
        material
    ;

    if (!A3D_GetPlayerTarget(playerid, x, y, z, type, hitid, material, 4.0)) {
        return 1;
    }

    if (type != A3D_HIT_OBJECT) {
        return 1;
    }

    A3D_ApplyImpulse(Physic:hitid, 0.0, 0.0, 30.0);

    return 1;
}
```

## Relacionado

- [A3D_GetScreenTarget](A3D_GetScreenTarget-es): Encuentra qué muestra un punto de la pantalla de un jugador, como el lugar donde hizo clic en una cuadrícula de text draws.
- [A3D_RayCast](A3D_RayCast-es): Encuentra lo primero que toca un segmento entre dos puntos.
- [A3D_WorldToScreen](A3D_WorldToScreen-es): Encuentra dónde aparece un punto del mundo en la pantalla de un jugador.
