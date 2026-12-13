[English](A3D_SetExtra) | [Español](A3D_SetExtra-es) | **Português** | [Русский](A3D_SetExtra-ru)

Guarda um número num objeto com física, como o item que ele representa.

```pawn
native bool:A3D_SetExtra(Physic:physicid, slot, value);
```

## Parâmetros

| Parâmetro | Descrição |
| --- | --- |
| `Physic:physicid` | Objeto com física a mudar. |
| `slot` | Posição do número, de `0` a `7`, ou um `A3D_EXTRA_KEY`. |
| `value` | Número a guardar. |

## Retorno

- `true` quando o número foi guardado.
- `false` quando `physicid` não é um objeto com física ou `slot` está fora do intervalo.

## Observações

Todo objeto com física guarda oito números, nas posições de `0` a `7`, que começam em `0` e são apagados quando o objeto é destruído. Eles deixam uma callback saber o que um objeto representa sem fazer busca, como o item que ele é, o jogador que arremessou ou um objeto do streamer.

Um valor com tag é guardado com `_:` e lido de volta com a tag dele.

Dois scripts que usam a mesma posição sobrescrevem um ao outro. Por isso uma biblioteca guarda os números dela sob uma chave própria, `A3D_EXTRA_KEY(key)`, com uma chave como as três letras do nome dela, igual ao `E_STREAMER_CUSTOM` para os itens do streamer. Um objeto guarda quantas chaves os scripts derem, numa lista criada com a primeira chave, e a [A3D_HasExtra](A3D_HasExtra-pt-BR) separa uma chave que vale `0` de uma que nunca foi definida.

## Exemplo

Devolve um item arremessado para o dono quando ele para.

```pawn
#define THROWN_ITEM (0)
#define THROWN_BY (1)

stock Physic:ThrowItem(playerid, itemid, Float:x, Float:y, Float:z) {
    new const
        Physic:item = A3D_CreateBox(1271, 0.7, 0.8, 0.7, x, y, z, 0.0, 0.0, 0.0, 10.0)
    ;

    A3D_SetExtra(item, THROWN_ITEM, itemid);
    A3D_SetExtra(item, THROWN_BY, playerid);

    return item;
}

public A3D_OnStopped(Physic:physicid, Float:x, Float:y, Float:z) {
    SendClientMessage(
        A3D_GetExtra(physicid, THROWN_BY),
        -1,
        "Your item %i landed.", A3D_GetExtra(physicid, THROWN_ITEM)
    );

    return 1;
}
```

## Relacionadas

- [A3D_GetExtra](A3D_GetExtra-pt-BR): Lê um número guardado num objeto com física com a `A3D_SetExtra`.
- [A3D_HasExtra](A3D_HasExtra-pt-BR): Se um objeto com física guarda um número numa posição: sempre para as posições de `0` a `7`, e para uma chave depois que ela foi definida.
- [A3D_RemoveExtra](A3D_RemoveExtra-pt-BR): Esquece um número guardado num objeto com física: uma chave some, e uma posição de `0` a `7` volta a `0`.
- [A3D_OnCollided](A3D_OnCollided-pt-BR): Um objeto com física móvel bateu em algo mais rápido que a velocidade de colisão dele.
- [A3D_OnStopped](A3D_OnStopped-pt-BR): Um objeto com física móvel parou, ou caiu abaixo de `3dandreas.floor` e foi parado ali.
