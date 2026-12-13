[English](A3D_RemoveExtra) | [Español](A3D_RemoveExtra-es) | **Português** | [Русский](A3D_RemoveExtra-ru)

Esquece um número guardado num objeto com física: uma chave some, e uma posição de `0` a `7` volta a `0`.

```pawn
native bool:A3D_RemoveExtra(Physic:physicid, slot);
```

## Parâmetros

| Parâmetro | Descrição |
| --- | --- |
| `Physic:physicid` | Objeto com física a mudar. |
| `slot` | Posição do número, de `0` a `7`, ou um `A3D_EXTRA_KEY`. |

## Retorno

- `true` quando o número foi esquecido.
- `false` quando `physicid` não é um objeto com física ou ele não guardava essa chave.

## Observações

Destruir o objeto esquece todos os números que ele guarda, então um script só remove uma chave de um objeto que continua existindo, como um caixote passado de um trabalho para outro.

## Exemplo

Libera um caixote de um trabalho sem destruir ele.

```pawn
#define JOB_KEY A3D_EXTRA_KEY(0x6A6F62)

stock ReleaseCrate(Physic:physicid) {
    A3D_RemoveExtra(physicid, JOB_KEY);
}
```

## Relacionadas

- [A3D_SetExtra](A3D_SetExtra-pt-BR): Guarda um número num objeto com física, como o item que ele representa.
- [A3D_HasExtra](A3D_HasExtra-pt-BR): Se um objeto com física guarda um número numa posição: sempre para as posições de `0` a `7`, e para uma chave depois que ela foi definida.
