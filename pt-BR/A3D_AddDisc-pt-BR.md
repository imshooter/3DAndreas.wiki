[English](A3D_AddDisc) | [Español](A3D_AddDisc-es) | **Português** | [Русский](A3D_AddDisc-ru)

Adiciona um disco na mesa.

```pawn
native A3D_AddDisc(DiscTable:tableid, Float:x, Float:y, Float:radius, Float:bounce = 0.95);
```

## Parâmetros

| Parâmetro | Descrição | Padrão |
| --- | --- | --- |
| `DiscTable:tableid` | A mesa. | |
| `Float:x` | O centro dele, no eixo X da mesa. | |
| `Float:y` | O centro dele, no eixo Y. | |
| `Float:radius` | O raio dele. | |
| `Float:bounce` | Parte da velocidade de uma batida que volta, na média com a do outro disco. | `0.95` |

## Retorno

- O índice do disco, contado a partir de `0`.
- `-1` quando a mesa não existe, um valor não é um número ou o raio não é maior que `0.0`.

## Observações

Os discos são numerados na ordem em que são adicionados e mantêm o número enquanto a mesa existir. Dois discos que batem dividem a velocidade ao longo da linha entre os centros, como duas bolas do mesmo peso.

## Exemplo

Arma quinze bolas em triângulo, com a ponta em `x` e a um milímetro umas das outras.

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

## Relacionadas

- [A3D_SetDiscPosition](A3D_SetDiscPosition-pt-BR): Coloca um disco no lugar. Uma execução deixa cada disco onde ele parou.
- [A3D_RunDiscTable](A3D_RunDiscTable-pt-BR): Põe um disco em movimento e calcula cada passo até todos os discos pararem, substituindo os passos da última execução.
