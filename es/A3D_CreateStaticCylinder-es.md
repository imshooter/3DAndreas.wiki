[English](A3D_CreateStaticCylinder) | **Español** | [Português](A3D_CreateStaticCylinder-pt-BR) | [Русский](A3D_CreateStaticCylinder-ru)

Crea un cilindro vertical invisible que nunca se mueve, como una columna.

```pawn
native Physic:A3D_CreateStaticCylinder(
    Float:radius,
    Float:height,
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
| `Float:radius` | Radio del cilindro. |  |
| `Float:height` | Altura del cilindro. |  |
| `Float:x` | Posición de su centro en el eje X. |  |
| `Float:y` | Posición de su centro en el eje Y. |  |
| `Float:z` | Posición de su centro en el eje Z. |  |
| `Float:rx` | Rotación en el eje X. | `0.0` |
| `Float:ry` | Rotación en el eje Y. | `0.0` |
| `Float:rz` | Rotación en el eje Z. | `0.0` |
| `worldid` | Mundo virtual en el que choca, o `-1` para todos los mundos. | `-1` |
| `interiorid` | Interior al que pertenece, o `-1` para todos los interiores. | `-1` |

## Devuelve

- El objeto con física.
- `INVALID_PHYSIC_ID` si el radio o la altura no son positivos, o si el mundo está lleno.

## Observaciones

Antes de la rotación, el cilindro está de pie a lo largo de su eje Z, con la posición en la mitad de su altura. Una rotación de `90.0` en el eje X o en el Y lo acuesta.

Una columna redonda desvía las pelotas según el ángulo con que la golpean, mientras que una caja las devolvería en línea recta.

## Ejemplo

Coloca el poste de una canasta de baloncesto.

```pawn
public OnGameModeInit() {
    A3D_CreateStaticCylinder(0.1, 3.0, 1700.0, -2500.0, 14.0);

    return 1;
}
```

## Relacionado

- [A3D_CreateStaticBox](A3D_CreateStaticBox-es): Crea una caja invisible que nunca se mueve, como una pared o un suelo.
- [A3D_CreateStaticObject](A3D_CreateStaticObject-es): Crea un objeto con física que nunca se mueve, con la forma de la colisión de un modelo.
