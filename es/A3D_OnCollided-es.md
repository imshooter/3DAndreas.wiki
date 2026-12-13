[English](A3D_OnCollided) | **Español** | [Português](A3D_OnCollided-pt-BR) | [Русский](A3D_OnCollided-ru)

Un objeto con física móvil golpeó algo más rápido que su velocidad de colisión.

```pawn
public A3D_OnCollided(Physic:physicid, A3D_HIT:type, hitid, Float:x, Float:y, Float:z, Float:speed)
```

## Parámetros

| Parámetro | Descripción |
| --- | --- |
| `Physic:physicid` | Objeto con física que golpeó. |
| `A3D_HIT:type` | Lo que golpeó. |
| `hitid` | Modelo del objeto del mapa, o el objeto con física, objeto estático, jugador, vehículo o actor que golpeó. |
| `Float:x` | Punto de contacto en el eje X. |
| `Float:y` | Punto de contacto en el eje Y. |
| `Float:z` | Punto de contacto en el eje Z. |
| `Float:speed` | Velocidad del impacto, en metros por segundo. |

## Observaciones

El callback llega una vez cuando empieza un contacto, nunca mientras dura. Se llama en el script que creó el objeto, después del paso que vio el impacto, y su valor de retorno no se usa.

- `speed` es la velocidad con la que se encontraron los dos cuerpos, a lo largo de la línea del contacto. Los contactos más lentos que la velocidad de colisión del objeto, `3dandreas.collision_speed` por defecto, no llaman a nada. Consulta [A3D_SetCollisionSpeed](A3D_SetCollisionSpeed-es).
- Cuando dos objetos móviles chocan, cada uno recibe su propia llamada, en el script que lo creó, con el otro como `hitid`.
- Solo los objetos móviles reciben llamadas. El mapa, los objetos estáticos, los jugadores, los vehículos y los actores son lo que golpean.
- Un objeto que se duerme pierde sus contactos, así que aquello sobre lo que descansa cuenta como un contacto nuevo cuando se despierta. Una velocidad de colisión mayor que cero los deja fuera.

Es seguro destruir el objeto dentro del callback.

## Ejemplo

Hiere a un jugador según la velocidad de lo que lo golpea.

```pawn
public A3D_OnCollided(Physic:physicid, A3D_HIT:type, hitid, Float:x, Float:y, Float:z, Float:speed) {
    if (type != A3D_HIT_PLAYER) {
        return 1;
    }

    new
        Float:health
    ;

    GetPlayerHealth(hitid, health);
    SetPlayerHealth(hitid, health - speed * 2.0);

    return 1;
}
```

## Relacionado

- [A3D_SetCollisionSpeed](A3D_SetCollisionSpeed-es): Fija el impacto más lento de un objeto con física móvil que llama a `A3D_OnCollided`.
- [A3D_OnStopped](A3D_OnStopped-es): Un objeto con física móvil quedó en reposo, o cayó por debajo de `3dandreas.floor` y se detuvo allí.
- [A3D_SetExtra](A3D_SetExtra-es): Guarda un número en un objeto con física, como el ítem que representa.
