[English](A3D_HasExtra) | [Español](A3D_HasExtra-es) | **Português** | [Русский](A3D_HasExtra-ru)

Se um objeto com física guarda um número numa posição: sempre para as posições de `0` a `7`, e para uma chave depois que ela foi definida.

```pawn
native bool:A3D_HasExtra(Physic:physicid, slot);
```

## Parâmetros

| Parâmetro | Descrição |
| --- | --- |
| `Physic:physicid` | Objeto com física a ler. |
| `slot` | Posição do número, de `0` a `7`, ou um `A3D_EXTRA_KEY`. |

## Retorno

- `true` quando o objeto guarda um número ali.
- `false` quando não guarda nenhum ou `physicid` não é um objeto com física.

## Observações

A [A3D_GetExtra](A3D_GetExtra-pt-BR) lê `0` para uma chave que nunca foi definida, então uma biblioteca pergunta isto antes quando `0` é um dos valores que ela guarda, como o primeiro id dos registros dela. Todos os objetos com física passam pelas mesmas callbacks, e as chaves dizem quais uma biblioteca criou.

## Exemplo

Acha o caixote que um raio acertou, se acertou algum.

```pawn
#define CRATE_KEY A3D_EXTRA_KEY(0x637274)

stock GetPhysicCrate(Physic:physicid) {
    if (!A3D_HasExtra(physicid, CRATE_KEY)) {
        return -1;
    }

    return A3D_GetExtra(physicid, CRATE_KEY);
}
```

## Relacionadas

- [A3D_SetExtra](A3D_SetExtra-pt-BR): Guarda um número num objeto com física, como o item que ele representa.
- [A3D_GetExtra](A3D_GetExtra-pt-BR): Lê um número guardado num objeto com física com a `A3D_SetExtra`.
- [A3D_RemoveExtra](A3D_RemoveExtra-pt-BR): Esquece um número guardado num objeto com física: uma chave some, e uma posição de `0` a `7` volta a `0`.
