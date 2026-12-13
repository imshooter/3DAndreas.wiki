[English](A3D_SetDiscPosition) | [Español](A3D_SetDiscPosition-es) | **Português** | [Русский](A3D_SetDiscPosition-ru)

Coloca um disco no lugar. Uma execução deixa cada disco onde ele parou.

```pawn
native bool:A3D_SetDiscPosition(DiscTable:tableid, disc, Float:x, Float:y);
```

## Parâmetros

| Parâmetro | Descrição |
| --- | --- |
| `DiscTable:tableid` | A mesa. |
| `disc` | O disco. |
| `Float:x` | O centro dele, no eixo X da mesa. |
| `Float:y` | O centro dele, no eixo Y. |

## Retorno

- `true` quando o disco foi colocado.
- `false` quando a mesa ou o disco não existem, ou um valor não é um número.

## Observações

O lugar não é conferido contra as tabelas nem contra os outros discos, então um script que coloca um disco na mão mantém ele longe deles.

## Exemplo

Coloca a bola branca onde um jogador colocou, a não ser que outra bola esteja ali.

```pawn
stock bool:PlaceCueBall(DiscTable:tableid, cue, count, Float:x, Float:y, Float:radius) {
    new
        Float:otherX,
        Float:otherY
    ;

    for (new i; i != count; ++i) {
        if (i != cue && A3D_IsDiscOnTable(tableid, i) && A3D_GetDiscPosition(tableid, i, otherX, otherY) && VectorSize(otherX - x, otherY - y, 0.0) < radius * 2.0) {
            return false;
        }
    }
    return A3D_SetDiscPosition(tableid, cue, x, y);
}
```

## Relacionadas

- [A3D_GetDiscPosition](A3D_GetDiscPosition-pt-BR): Onde um disco está, ou onde ele caiu.
- [A3D_SetDiscOnTable](A3D_SetDiscOnTable-pt-BR): Põe um disco de volta na mesa ou tira ele dela. Uma execução tira os discos que caem numa caçapa.
