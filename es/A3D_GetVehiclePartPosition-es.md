[English](A3D_GetVehiclePartPosition) | **Español** | [Português](A3D_GetVehiclePartPosition-pt-BR) | [Русский](A3D_GetVehiclePartPosition-ru)

Encuentra dónde está en el mundo una parte de un vehículo, como el maletero para que un jugador lo abra o la tapa del depósito para repostar.

Las partes salen del tamaño del modelo y de los lugares que da el juego para sus asientos, ruedas y tapa del depósito. Los parachoques están en los extremos de la caja, a la altura que les da el juego; las puertas, en sus lados, a la altura de los asientos; y el conductor va a la izquierda.

```pawn
native bool:A3D_GetVehiclePartPosition(vehicleid, A3D_PART:part, &Float:x, &Float:y, &Float:z);
```

## Parámetros

| Parámetro | Descripción |
| --- | --- |
| `vehicleid` | Vehículo que se lee. |
| `A3D_PART:part` | Parte que se busca. |
| `&Float:x` | Posición de la parte en el eje X. |
| `&Float:y` | Posición en el eje Y. |
| `&Float:z` | Posición en el eje Z. |

## Devuelve

- `true` si se escribió la posición.
- `false` si no existe ese vehículo o si su modelo no tiene esa parte.

## Observaciones

Los lugares salen de los datos que el juego da a cada modelo: su tamaño, la posición de los asientos delanteros y traseros, de las ruedas y de la tapa del depósito, y la altura de los parachoques. [Partes de vehículos](Vehicle-Parts-es) explica cómo se coloca cada parte.

Un modelo sin esa parte devuelve `false`, como un vehículo sin asientos traseros, sin ruedas centrales o sin tapa del depósito.

## Ejemplo

Deja repostar a un jugador solo junto a la tapa del depósito.

```pawn
stock bool:IsAtPetrolCap(playerid, vehicleid) {
    new
        Float:x,
        Float:y,
        Float:z
    ;

    if (!A3D_GetVehiclePartPosition(vehicleid, A3D_PART_PETROL_CAP, x, y, z)) {
        return false;
    }

    return GetPlayerDistanceFromPoint(playerid, x, y, z) < 1.5;
}
```

## Relacionado

- [A3D_GetVehicleOffsetPosition](A3D_GetVehicleOffsetPosition-es): Encuentra dónde queda en el mundo un punto dado respecto a un vehículo, tal como está colocado e inclinado ahora.
- [A3D_GetVehiclePositionOffset](A3D_GetVehiclePositionOffset-es): Encuentra dónde queda un punto del mundo respecto a un vehículo, como si un jugador está detrás de él.
