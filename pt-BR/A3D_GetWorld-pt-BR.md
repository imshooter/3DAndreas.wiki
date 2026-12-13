[English](A3D_GetWorld) | [Español](A3D_GetWorld-es) | **Português** | [Русский](A3D_GetWorld-ru)

O mundo virtual de um objeto com física.

```pawn
native A3D_GetWorld(Physic:physicid);
```

## Parâmetros

| Parâmetro | Descrição |
| --- | --- |
| `Physic:physicid` | Objeto com física a ler. |

## Retorno

- O mundo, `-1` para todos os mundos.
- `-1` quando `physicid` não é um objeto com física.

## Observações

`-1` é tanto um objeto de todos os mundos quanto a resposta para um id que não é um objeto com física. A [A3D_IsValidObject](A3D_IsValidObject-pt-BR) separa os dois casos.

## Relacionadas

- [A3D_SetWorld](A3D_SetWorld-pt-BR): Leva um objeto com física, um objeto estático ou uma zona para outro mundo virtual.
