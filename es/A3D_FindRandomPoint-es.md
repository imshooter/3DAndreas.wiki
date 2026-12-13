[English](A3D_FindRandomPoint) | **Español** | [Português](A3D_FindRandomPoint-pt-BR) | [Русский](A3D_FindRandomPoint-ru)

Encuentra un lugar aleatorio en el suelo alrededor de un punto donde quepa algo, como un spawn o un ítem tirado.

El lugar está sobre un suelo que mira hacia arriba con una inclinación de hasta 45 grados, fuera del agua, con espacio para una esfera de `clearance` apoyada en él, libre del mapa y de todo tipo de cuerpo.

```pawn
native bool:A3D_FindRandomPoint(
    Float:x,
    Float:y,
    Float:z,
    Float:radius,
    &Float:spotX,
    &Float:spotY,
    &Float:spotZ,
    Float:height = 5.0,
    Float:clearance = 0.5,
    worldid = -1,
    interiorid = -1
);
```

## Parámetros

| Parámetro | Descripción | Por defecto |
| --- | --- | --- |
| `Float:x` | Centro en el eje X. |  |
| `Float:y` | Centro en el eje Y. |  |
| `Float:z` | Centro en el eje Z. |  |
| `Float:radius` | Distancia al centro dentro de la que buscar. |  |
| `&Float:spotX` | Lugar encontrado en el eje X. |  |
| `&Float:spotY` | Lugar encontrado en el eje Y. |  |
| `&Float:spotZ` | Altura del suelo en ese lugar. |  |
| `Float:height` | Cuánto por encima y por debajo de `z` se busca el suelo. Dentro de un edificio tiene que quedar bajo el techo. | `5.0` |
| `Float:clearance` | Radio del espacio necesario. | `0.5` |
| `worldid` | Mundo virtual en el que buscar, o `-1` para todos los mundos. | `-1` |
| `interiorid` | Interior al que se aplica, o `-1` para todos los interiores. | `-1` |

## Devuelve

- `true` si se encontró un lugar.
- `false` si ninguno de los 16 intentos lo encontró.

## Cómo funciona

La native hace hasta 16 intentos. Cada uno elige al azar una columna dentro del círculo, repartidas por igual sobre su área, y la recorre hacia abajo desde `z + height` hasta `z - height` buscando el mapa y los objetos estáticos. La columna se acepta cuando:

1. el suelo mira hacia arriba con una inclinación de hasta 45 grados respecto a la vertical;
2. el suelo está fuera del agua;
3. una esfera de `clearance` apoyada en el suelo no toca nada, ni el mapa ni ningún tipo de cuerpo.

El punto que se escribe está sobre el suelo. Súmale la altura de lo que se coloca allí, cerca de un metro para un jugador.

Dentro de un edificio, mantén `z + height` bajo el techo, o las columnas encontrarán el tejado. Los lugares cambian de una llamada a otra. Cuando fallan los 16 intentos, como en una sala llena o en una colina empinada, la native devuelve `false`.

## Ejemplo

Esparce el botín de una caja a su alrededor.

```pawn
stock ScatterLoot(Float:x, Float:y, Float:z, count) {
    new
        Float:spotX,
        Float:spotY,
        Float:spotZ
    ;

    for (new i; i != count; ++i) {
        if (!A3D_FindRandomPoint(x, y, z, 4.0, spotX, spotY, spotZ, 3.0, 0.3)) {
            continue;
        }

        CreatePickup(1212, 1, spotX, spotY, spotZ + 0.5);
    }
}
```

## Relacionado

- [A3D_FindGround](A3D_FindGround-es): Encuentra el suelo bajo un punto.
- [A3D_IsModelColliding](A3D_IsModelColliding-es): Si un modelo tocaría algo en una posición.
- [A3D_IsPointInsideMap](A3D_IsPointInsideMap-es): Si un punto está dentro de la colisión del mapa, como un jugador que cayó bajo el suelo o dentro de un modelo cerrado.
