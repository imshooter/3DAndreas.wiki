[English](A3D_CreateStaticBox) | **Español** | [Português](A3D_CreateStaticBox-pt-BR) | [Русский](A3D_CreateStaticBox-ru)

Crea una caja invisible que nunca se mueve, como una pared o un suelo.

```pawn
native Physic:A3D_CreateStaticBox(
    Float:sizeX,
    Float:sizeY,
    Float:sizeZ,
    Float:x,
    Float:y,
    Float:z,
    Float:rx = 0.0,
    Float:ry = 0.0,
    Float:rz = 0.0,
    worldid = -1,
    interiorid = -1
);
```

## Parámetros

| Parámetro | Descripción | Por defecto |
| --- | --- | --- |
| `Float:sizeX` | Tamaño en el eje X. |  |
| `Float:sizeY` | Tamaño en el eje Y. |  |
| `Float:sizeZ` | Tamaño en el eje Z. |  |
| `Float:x` | Posición en el eje X. |  |
| `Float:y` | Posición en el eje Y. |  |
| `Float:z` | Posición en el eje Z. |  |
| `Float:rx` | Rotación en el eje X. | `0.0` |
| `Float:ry` | Rotación en el eje Y. | `0.0` |
| `Float:rz` | Rotación en el eje Z. | `0.0` |
| `worldid` | Mundo virtual en el que choca, o `-1` para todos los mundos. | `-1` |
| `interiorid` | Interior al que pertenece, o `-1` para todos los interiores. | `-1` |

## Devuelve

- El objeto con física.
- `INVALID_PHYSIC_ID` si un tamaño no es positivo o si el mundo está lleno.

## Observaciones

Una caja invisible para paredes, suelos y superficies de mesas. Detiene los objetos con física y las consultas la encuentran como `A3D_HIT_STATIC`. Los jugadores y los vehículos la atraviesan, porque el juego no la conoce.

Su rebote empieza en `1.0`, así que no cambia el rebote de lo que la golpea. Un rebote de `0.0` anula todo rebote sobre ella, lo que sirve para el paño de una mesa.

## Ejemplo

Coloca el paño de una mesa de billar, que impide que las bolas boten.

```pawn
static
    Physic:gCloth
;

public OnGameModeInit() {
    gCloth = A3D_CreateStaticBox(2.2, 1.2, 0.1, 1700.0, -2500.0, 13.4);
    A3D_SetBounce(gCloth, 0.0);
    A3D_SetFriction(gCloth, 0.2);

    return 1;
}
```

## Relacionado

- [A3D_CreateStaticCylinder](A3D_CreateStaticCylinder-es): Crea un cilindro vertical invisible que nunca se mueve, como una columna.
- [A3D_CreateArea](A3D_CreateArea-es): Crea cuatro paredes alrededor de un rectángulo en el suelo.
- [A3D_CreateStaticObject](A3D_CreateStaticObject-es): Crea un objeto con física que nunca se mueve, con la forma de la colisión de un modelo.
- [A3D_CreateZone](A3D_CreateZone-es): Crea una zona con forma de caja que avisa cuándo entran y salen de ella los objetos con física móviles.
