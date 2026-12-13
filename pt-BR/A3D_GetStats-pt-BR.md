[English](A3D_GetStats) | [Español](A3D_GetStats-es) | **Português** | [Русский](A3D_GetStats-ru)

O que o componente fez desde que o servidor iniciou.

```pawn
native bool:A3D_GetStats(&active, &updates, &Float:milliseconds);
```

## Parâmetros

| Parâmetro | Descrição |
| --- | --- |
| `&active` | Corpos acordados agora: objetos com física móveis, zonas, e os jogadores, veículos e atores em movimento. |
| `&updates` | Atualizações de objetos enviadas aos jogadores. |
| `&Float:milliseconds` | Tempo gasto simulando e enviando atualizações. |

## Retorno

- `true` quando os números foram escritos.

## Observações

`updates` conta as mudanças de objetos enviadas desde que o servidor iniciou: uma para cada movimento, parada ou colocação de um objeto, seja qual for a quantidade de jogadores que recebe.

`milliseconds` é o tempo gasto simulando e calculando as atualizações, sem as callbacks que o componente chama. Leia duas vezes e divida a diferença pelos segundos entre as leituras para ter o custo por segundo. Veja [Desempenho](Performance-pt-BR).

## Exemplo

Imprime o que o componente gastou no último minuto.

```pawn
static
    gLastUpdates,
    Float:gLastMilliseconds
;

forward @Stats_Print();
public @Stats_Print() {
    new
        active,
        updates,
        Float:milliseconds
    ;

    A3D_GetStats(active, updates, milliseconds);
    printf(
        "3DAndreas: %i bodies awake, %i updates and %.1f ms in the last minute",
        active,
        updates - gLastUpdates,
        milliseconds - gLastMilliseconds
    );
    gLastUpdates = updates;
    gLastMilliseconds = milliseconds;

    return 1;
}

public OnGameModeInit() {
    SetTimer("@Stats_Print", 60000, true);

    return 1;
}
```

## Relacionadas

- [A3D_SetSyncError](A3D_SetSyncError-pt-BR): Define o quanto o objeto que os jogadores veem pode se afastar do corpo antes de um novo movimento ser enviado.
- [A3D_IsMoving](A3D_IsMoving-pt-BR): Se um objeto com física móvel está acordado, ou se um objeto estático ou uma zona está a caminho com a `A3D_MoveObject`.
