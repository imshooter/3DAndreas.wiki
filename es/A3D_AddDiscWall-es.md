[English](A3D_AddDiscWall) | **Español** | [Português](A3D_AddDiscWall-pt-BR) | [Русский](A3D_AddDiscWall-ru)

Añade una banda de un punto a otro. Los discos rebotan en sus dos lados y en sus extremos.

```pawn
native A3D_AddDiscWall(
    DiscTable:tableid,
    Float:fromX,
    Float:fromY,
    Float:toX,
    Float:toY,
    Float:bounce = 0.8,
    Float:keep = 0.95
);
```

## Parámetros

| Parámetro | Descripción | Por defecto |
| --- | --- | --- |
| `DiscTable:tableid` | La mesa. | |
| `Float:fromX` | Un extremo, en el eje X de la mesa. | |
| `Float:fromY` | Un extremo, en el eje Y. | |
| `Float:toX` | El otro extremo, en el eje X. | |
| `Float:toY` | El otro extremo, en el eje Y. | |
| `Float:bounce` | Parte de la velocidad hacia la banda que vuelve. | `0.8` |
| `Float:keep` | Parte de la velocidad a lo largo de la banda que se conserva. | `0.95` |

## Devuelve

- El índice de la banda, contando desde `0`.
- `-1` si la mesa no existe o si un valor no es un número.

## Observaciones

Una banda no tiene grosor, así que un disco la toca con su borde desde cualquiera de los dos lados. Sus extremos son esquinas redondeadas, como las puntas de las bandas junto a las troneras de una mesa de billar.

## Ejemplo

Seis bandas alrededor de una mesa, con huecos en las esquinas y en el centro de los lados largos para las troneras.

```pawn
stock AddCushions(DiscTable:tableid, Float:halfLength, Float:halfWidth, Float:gap) {
    A3D_AddDiscWall(tableid, -halfLength + gap, -halfWidth, -gap, -halfWidth);
    A3D_AddDiscWall(tableid, gap, -halfWidth, halfLength - gap, -halfWidth);
    A3D_AddDiscWall(tableid, -halfLength + gap, halfWidth, -gap, halfWidth);
    A3D_AddDiscWall(tableid, gap, halfWidth, halfLength - gap, halfWidth);
    A3D_AddDiscWall(tableid, -halfLength, -halfWidth + gap, -halfLength, halfWidth - gap);
    A3D_AddDiscWall(tableid, halfLength, -halfWidth + gap, halfLength, halfWidth - gap);
}
```

## Relacionado

- [A3D_AddDiscPocket](A3D_AddDiscPocket-es): Añade una tronera. Un disco cuyo borde llega a menos de `radius` de su centro cae en ella y sale de la mesa.
- [A3D_CreateDiscTable](A3D_CreateDiscTable-es): Crea una mesa de discos: círculos que se deslizan sobre un plano y chocan entre sí, con las bandas y las troneras de la mesa, como bolas de billar vistas desde arriba, discos de hockey o piedras de curling.
