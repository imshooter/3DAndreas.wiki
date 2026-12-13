[English](A3D_IsMoving) | [Español](A3D_IsMoving-es) | **Português** | [Русский](A3D_IsMoving-ru)

Se um objeto com física móvel está acordado, ou se um objeto estático ou uma zona está a caminho com a `A3D_MoveObject`.

```pawn
native bool:A3D_IsMoving(Physic:physicid);
```

## Parâmetros

| Parâmetro | Descrição |
| --- | --- |
| `Physic:physicid` | Objeto com física a conferir. |

## Retorno

- `true` quando ele se move.
- `false` quando está parado ou `physicid` não é um objeto com física móvel.

## Observações

Um objeto dorme quando se moveu menos de uns três centímetros por segundo durante meio segundo. Um objeto dormindo não custa nada para simular e não envia nada aos jogadores. A [A3D_OnStopped](A3D_OnStopped-pt-BR) é chamada quando ele dorme.

Um empurrão, uma velocidade nova, uma batida de algo acordado ou a remoção do que está embaixo dele acorda o objeto de novo.

## Exemplo

Espera todas as bolas de uma mesa pararem antes da próxima tacada.

```pawn
static
    Physic:gBalls[16]
;

stock bool:AreBallsResting() {
    for (new i; i != sizeof (gBalls); ++i) {
        if (A3D_IsMoving(gBalls[i])) {
            return false;
        }
    }

    return true;
}
```

## Relacionadas

- [A3D_OnStopped](A3D_OnStopped-pt-BR): Um objeto com física móvel parou, ou caiu abaixo de `3dandreas.floor` e foi parado ali.
- [A3D_GetSpeed](A3D_GetSpeed-pt-BR): A velocidade de um objeto com física móvel.
