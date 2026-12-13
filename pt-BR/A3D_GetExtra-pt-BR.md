[English](A3D_GetExtra) | [Español](A3D_GetExtra-es) | **Português** | [Русский](A3D_GetExtra-ru)

Lê um número guardado num objeto com física com a `A3D_SetExtra`.

```pawn
native A3D_GetExtra(Physic:physicid, slot);
```

## Parâmetros

| Parâmetro | Descrição |
| --- | --- |
| `Physic:physicid` | Objeto com física a ler. |
| `slot` | Posição do número, de `0` a `7`, ou um `A3D_EXTRA_KEY`. |

## Retorno

- O número, `0` quando nenhum foi guardado.
- `0` quando `physicid` não é um objeto com física ou `slot` está fora do intervalo.

## Observações

`0` é tanto um número guardado quanto a resposta para um id que não é um objeto com física. Não use `0` como um dos valores que significam algo, ou confira o id com a [A3D_IsValidObject](A3D_IsValidObject-pt-BR).

## Relacionadas

- [A3D_SetExtra](A3D_SetExtra-pt-BR): Guarda um número num objeto com física, como o item que ele representa.
