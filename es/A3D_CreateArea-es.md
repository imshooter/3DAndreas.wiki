[English](A3D_CreateArea) | **Español** | [Português](A3D_CreateArea-pt-BR) | [Русский](A3D_CreateArea-ru)

Crea cuatro paredes alrededor de un rectángulo en el suelo.

```pawn
stock bool:A3D_CreateArea(
    Float:minX,
    Float:minY,
    Float:maxX,
    Float:maxY,
    Float:minZ,
    Float:maxZ,
    Physic:walls[4],
    worldid = -1,
    Float:width = 0.2,
    interiorid = -1
)
```

## Parámetros

| Parámetro | Descripción | Por defecto |
| --- | --- | --- |
| `Float:minX` | Borde oeste. |  |
| `Float:minY` | Borde sur. |  |
| `Float:maxX` | Borde este. |  |
| `Float:maxY` | Borde norte. |  |
| `Float:minZ` | Base de las paredes. |  |
| `Float:maxZ` | Parte de arriba de las paredes. |  |
| `Physic:walls[4]` | Las cuatro paredes creadas: sur, norte, oeste y este. |  |
| `worldid` | Mundo virtual en el que chocan, o `-1` para todos los mundos. | `-1` |
| `Float:width` | Grosor de cada pared, por fuera del rectángulo. | `0.2` |
| `interiorid` | Interior en el que chocan, o `-1` para todos los interiores. | `-1` |

## Devuelve

- `true` si se crearon las cuatro paredes.
- `false` si el rectángulo está vacío o si el mundo está lleno.

## Observaciones

Un stock del include que crea cuatro cajas estáticas con [A3D_CreateStaticBox](A3D_CreateStaticBox-es). Las paredes quedan por fuera del rectángulo, así que todo el rectángulo queda libre por dentro. Las paredes sur y norte sobresalen `width` de las esquinas, lo que cierra las esquinas.

Si no se puede crear una pared, se destruyen las ya creadas y la función devuelve `false`. Cada pared es un objeto estático independiente, que se destruye con [A3D_DestroyObject](A3D_DestroyObject-es).

## Ejemplo

Mantiene las pelotas de un juego dentro de una cancha.

```pawn
static
    Physic:gPitch[4]
;

public OnGameModeInit() {
    if (!A3D_CreateArea(1680.0, -2520.0, 1720.0, -2480.0, 12.5, 15.5, gPitch)) {
        print("The pitch could not be walled.");
    }

    return 1;
}

public OnGameModeExit() {
    for (new i; i != sizeof (gPitch); ++i) {
        A3D_DestroyObject(gPitch[i]);
    }

    return 1;
}
```

## Relacionado

- [A3D_CreateStaticBox](A3D_CreateStaticBox-es): Crea una caja invisible que nunca se mueve, como una pared o un suelo.
- [A3D_DestroyObject](A3D_DestroyObject-es): Destruye un objeto con física, un objeto estático o una zona, y el objeto global que lo muestra.
