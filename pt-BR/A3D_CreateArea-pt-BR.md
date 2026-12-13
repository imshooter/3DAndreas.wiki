[English](A3D_CreateArea) | [Español](A3D_CreateArea-es) | **Português** | [Русский](A3D_CreateArea-ru)

Cria quatro paredes em volta de um retângulo no chão.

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

## Parâmetros

| Parâmetro | Descrição | Padrão |
| --- | --- | --- |
| `Float:minX` | Borda oeste. |  |
| `Float:minY` | Borda sul. |  |
| `Float:maxX` | Borda leste. |  |
| `Float:maxY` | Borda norte. |  |
| `Float:minZ` | Base das paredes. |  |
| `Float:maxZ` | Topo das paredes. |  |
| `Physic:walls[4]` | As quatro paredes criadas: sul, norte, oeste e leste. |  |
| `worldid` | Mundo virtual em que elas colidem, ou `-1` para todos os mundos. | `-1` |
| `Float:width` | Espessura de cada parede, do lado de fora do retângulo. | `0.2` |
| `interiorid` | Interior em que elas colidem, ou `-1` para todos os interiores. | `-1` |

## Retorno

- `true` quando as quatro paredes foram criadas.
- `false` quando o retângulo é vazio ou o mundo está cheio.

## Observações

Um stock do include que cria quatro caixas estáticas com a [A3D_CreateStaticBox](A3D_CreateStaticBox-pt-BR). As paredes ficam do lado de fora do retângulo, então o retângulo inteiro fica livre por dentro. As paredes sul e norte passam dos cantos em `width`, o que fecha os cantos.

Quando uma parede não pode ser criada, as já criadas são destruídas e a função retorna `false`. Cada parede é um objeto estático separado, destruído com a [A3D_DestroyObject](A3D_DestroyObject-pt-BR).

## Exemplo

Mantém as bolas de um jogo dentro de um campo.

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

## Relacionadas

- [A3D_CreateStaticBox](A3D_CreateStaticBox-pt-BR): Cria uma caixa invisível que nunca se move, como uma parede ou um piso.
- [A3D_DestroyObject](A3D_DestroyObject-pt-BR): Destrói um objeto com física, um objeto estático ou uma zona, e o objeto global que o mostra.
