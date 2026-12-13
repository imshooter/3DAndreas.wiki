[English](A3D_IsValidObject) | [Español](A3D_IsValidObject-es) | **Português** | [Русский](A3D_IsValidObject-ru)

Se um objeto com física, um objeto estático ou uma zona existe.

```pawn
native bool:A3D_IsValidObject(Physic:physicid);
```

## Parâmetros

| Parâmetro | Descrição |
| --- | --- |
| `Physic:physicid` | Objeto com física a conferir. |

## Retorno

- `true` quando existe.
- `false` quando não existe.

## Observações

Os ids são reaproveitados, então um id válido pode ser de um objeto mais novo que aquele que um script guardou há tempos. Guarde os ids em variáveis que são zeradas no destroy, ou marque os objetos com a [A3D_SetExtra](A3D_SetExtra-pt-BR).

## Exemplo

```pawn
stock bool:IsBallInPlay(Physic:ball) {
    if (!A3D_IsValidObject(ball)) {
        return false;
    }

    return A3D_IsMoving(ball);
}
```

## Relacionadas

- [A3D_DestroyObject](A3D_DestroyObject-pt-BR): Destrói um objeto com física, um objeto estático ou uma zona, e o objeto global que o mostra.
- [A3D_SetExtra](A3D_SetExtra-pt-BR): Guarda um número num objeto com física, como o item que ele representa.
