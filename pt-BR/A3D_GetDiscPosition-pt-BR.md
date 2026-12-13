[English](A3D_GetDiscPosition) | [Español](A3D_GetDiscPosition-es) | **Português** | [Русский](A3D_GetDiscPosition-ru)

Onde um disco está, ou onde ele caiu.

```pawn
native bool:A3D_GetDiscPosition(DiscTable:tableid, disc, &Float:x, &Float:y);
```

## Parâmetros

| Parâmetro | Descrição |
| --- | --- |
| `DiscTable:tableid` | A mesa. |
| `disc` | O disco. |
| `&Float:x` | O centro dele, no eixo X da mesa. |
| `&Float:y` | O centro dele, no eixo Y. |

## Retorno

- `true` quando o disco existe.
- `false` quando a mesa ou o disco não existem.

## Exemplo

Coloca o objeto de um disco onde o disco está, numa mesa cujo centro fica em `tableX`, `tableY` no mundo.

```pawn
stock ShowDisc(objectid, DiscTable:tableid, disc, Float:tableX, Float:tableY, Float:z) {
    new
        Float:x,
        Float:y
    ;

    if (A3D_GetDiscPosition(tableid, disc, x, y)) {
        SetObjectPos(objectid, tableX + x, tableY + y, z);
    }
}
```

## Relacionadas

- [A3D_SetDiscPosition](A3D_SetDiscPosition-pt-BR): Coloca um disco no lugar. Uma execução deixa cada disco onde ele parou.
- [A3D_GetDiscStep](A3D_GetDiscStep-pt-BR): Um passo da última execução.
