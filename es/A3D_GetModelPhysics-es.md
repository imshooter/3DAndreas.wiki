[English](A3D_GetModelPhysics) | **Español** | [Português](A3D_GetModelPhysics-pt-BR) | [Русский](A3D_GetModelPhysics-ru)

Encuentra cómo mueve el juego un modelo que se puede derribar, como un cubo de basura o una caja, en los valores que reciben las natives de este include.

Los valores salen de object.dat. La flotabilidad es `100.0` dividido por la parte del objeto que el juego mantiene bajo el agua, y la amortiguación corresponde a la resistencia del aire del juego a 50 fotogramas por segundo.

```pawn
native bool:A3D_GetModelPhysics(
    modelid,
    &Float:mass,
    &Float:bounce,
    &Float:buoyancy,
    &Float:damping
);
```

## Parámetros

| Parámetro | Descripción |
| --- | --- |
| `modelid` | Modelo que se lee. |
| `&Float:mass` | Masa en kilogramos, para `A3D_CreateObject`. |
| `&Float:bounce` | Rebote, para `A3D_SetBounce`. |
| `&Float:buoyancy` | Flotabilidad, para `A3D_SetBuoyancy`. |
| `&Float:damping` | Pérdida de velocidad, para el valor `linear` de `A3D_SetDamping`. |

## Devuelve

- `true` si se escribieron los valores.
- `false` si el juego nunca mueve el modelo o si la base de datos no tiene esos datos.

## Observaciones

Solo los 826 modelos de `object.dat` tienen estos datos: cubos de basura, cajas, conos, barriles y demás objetos que el juego deja derribar a los jugadores. Los valores se convierten a lo que reciben las natives del include:

| Valor | De `object.dat` |
| --- | --- |
| `mass` | La masa, sin cambios. |
| `bounce` | La elasticidad, sin cambios. |
| `buoyancy` | `100.0` dividido por la parte del objeto que el juego mantiene bajo el agua. |
| `damping` | La resistencia del aire, convertida en pérdida de velocidad por segundo a los 50 fotogramas por segundo del juego. |

Algunos valores del juego son raros. La pelota de playa pesa 1.000 kilogramos, y varios objetos que nunca deberían moverse pesan 99.999. Revisa la masa antes de usarla.

## Ejemplo

Crea un objeto que se mueve como lo mueve el juego.

```pawn
stock Physic:CreateGameObject(modelid, Float:x, Float:y, Float:z) {
    new
        Float:mass,
        Float:bounce,
        Float:buoyancy,
        Float:damping,
        Physic:physicid
    ;

    if (!A3D_GetModelPhysics(modelid, mass, bounce, buoyancy, damping)) {
        return A3D_CreateObject(modelid, x, y, z);
    }

    physicid = A3D_CreateObject(modelid, x, y, z, 0.0, 0.0, 0.0, mass);
    A3D_SetBounce(physicid, bounce);
    A3D_SetBuoyancy(physicid, buoyancy);
    A3D_SetDamping(physicid, damping, 0.3);

    return physicid;
}
```

## Relacionado

- [A3D_CreateObject](A3D_CreateObject-es): Crea un objeto con física móvil con la forma de la colisión de un modelo, o como lo describe `models.json`.
- [A3D_SetBounce](A3D_SetBounce-es): Fija cuánto rebota un objeto con física.
- [A3D_SetBuoyancy](A3D_SetBuoyancy-es): Hace que un objeto con física móvil flote en el agua del mapa.
- [A3D_SetDamping](A3D_SetDamping-es): Fija lo rápido que un objeto con física móvil pierde velocidad y giro por sí solo.
