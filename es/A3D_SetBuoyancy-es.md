[English](A3D_SetBuoyancy) | **Español** | [Português](A3D_SetBuoyancy-pt-BR) | [Русский](A3D_SetBuoyancy-ru)

Hace que un objeto con física móvil flote en el agua del mapa.

Sin esto, los objetos se hunden como piedras. Un objeto flota con `1.0 / buoyancy` de su volumen bajo la superficie: `2.0` flota con la mitad sumergida, `1.0` se queda a cualquier profundidad, y menos se hunde despacio. Mientras toca el agua pierde `drag` de su velocidad por segundo, así que se calma y queda en reposo. `A3D_GetModelPhysics` da la flotabilidad que usa el juego para un modelo.

```pawn
native bool:A3D_SetBuoyancy(Physic:physicid, Float:buoyancy, Float:drag = 1.0);
```

## Parámetros

| Parámetro | Descripción | Por defecto |
| --- | --- | --- |
| `Physic:physicid` | Objeto con física que se cambia. |  |
| `Float:buoyancy` | Cuánto flota, o `0.0` para que deje de flotar. |  |
| `Float:drag` | Parte de su velocidad que le quita el agua cada segundo. | `1.0` |

## Devuelve

- `true` si se fijó la flotabilidad.
- `false` si `physicid` no es un objeto con física móvil o si un valor es negativo.

## Observaciones

El agua es la de la [base de datos del mapa](Map-Database-es). Con una base de datos de ColAndreas no hay agua y nada flota.

El empuje del agua actúa sobre la parte del objeto que está bajo la superficie, así que un objeto se balancea y se asienta a la profundidad que da su flotabilidad. Una flotabilidad de `2.0` flota con la mitad del objeto sumergida, y `4.0`, con un cuarto. Mientras el objeto toca el agua, `drag` le quita esa parte de su velocidad cada segundo, así que se calma y queda en reposo.

El agua de un interior colocado sobre la ciudad solo empuja a los objetos que están en ella, sin nada del mapa entre ellos y su superficie.

## Ejemplo

Lanza al mar una caja que flota como en el juego.

```pawn
stock Physic:ThrowCrate(Float:x, Float:y, Float:z) {
    new
        Float:mass,
        Float:bounce,
        Float:buoyancy,
        Float:damping,
        Physic:crate
    ;

    A3D_GetModelPhysics(1271, mass, bounce, buoyancy, damping);
    crate = A3D_CreateObject(1271, x, y, z, 0.0, 0.0, 0.0, mass);
    A3D_SetBuoyancy(crate, buoyancy);
    A3D_SetVelocity(crate, 0.0, 6.0, 3.0);

    return crate;
}
```

## Relacionado

- [A3D_GetModelPhysics](A3D_GetModelPhysics-es): Encuentra cómo mueve el juego un modelo que se puede derribar, como un cubo de basura o una caja, en los valores que reciben las natives de este include.
- [A3D_GetWaterLevel](A3D_GetWaterLevel-es): Encuentra la altura del agua en un punto del mapa.
- [A3D_IsPointInWater](A3D_IsPointInWater-es): Si un punto está en el agua del mapa.
- [A3D_SetDamping](A3D_SetDamping-es): Fija lo rápido que un objeto con física móvil pierde velocidad y giro por sí solo.
