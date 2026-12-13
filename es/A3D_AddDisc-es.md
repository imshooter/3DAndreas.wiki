[English](A3D_AddDisc) | **Español** | [Português](A3D_AddDisc-pt-BR) | [Русский](A3D_AddDisc-ru)

Añade un disco a la mesa.

```pawn
native A3D_AddDisc(DiscTable:tableid, Float:x, Float:y, Float:radius, Float:bounce = 0.95);
```

## Parámetros

| Parámetro | Descripción | Por defecto |
| --- | --- | --- |
| `DiscTable:tableid` | La mesa. | |
| `Float:x` | Su centro, en el eje X de la mesa. | |
| `Float:y` | Su centro, en el eje Y. | |
| `Float:radius` | Su radio. | |
| `Float:bounce` | Parte de la velocidad de un choque que vuelve, promediada con la del otro disco. | `0.95` |

## Devuelve

- El índice del disco, contando desde `0`.
- `-1` si la mesa no existe, si un valor no es un número o si el radio no es mayor que `0.0`.

## Observaciones

Los discos se numeran en el orden en que se añaden y conservan su número mientras exista la mesa. Dos discos que chocan se reparten la velocidad a lo largo de la línea entre sus centros, como dos bolas del mismo peso.

## Ejemplo

Coloca quince bolas en triángulo, con la punta en `x` y a un milímetro unas de otras.

```pawn
stock AddRack(DiscTable:tableid, Float:x, Float:y, Float:radius) {
    new const
        Float:apart = radius * 2.0 + 0.001
    ;

    for (new i; i != 5; ++i) {
        for (new j; j <= i; ++j) {
            A3D_AddDisc(tableid, x + apart * 0.8661 * float(i), y + apart * 0.5 * float(2 * j - i), radius);
        }
    }
}
```

## Relacionado

- [A3D_SetDiscPosition](A3D_SetDiscPosition-es): Coloca un disco. Una ejecución deja cada disco donde se detuvo.
- [A3D_RunDiscTable](A3D_RunDiscTable-es): Pone un disco en movimiento y calcula cada paso hasta que todos los discos se detienen, reemplazando los pasos de la última ejecución.
