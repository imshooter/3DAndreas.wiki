[English](A3D_GetInterior) | [Español](A3D_GetInterior-es) | **Português** | [Русский](A3D_GetInterior-ru)

O interior de um objeto com física.

```pawn
native A3D_GetInterior(Physic:physicid);
```

## Parâmetros

| Parâmetro | Descrição |
| --- | --- |
| `Physic:physicid` | Objeto com física a ler. |

## Retorno

- O interior, `-1` para todos os interiores.
- `-1` quando `physicid` não é um objeto com física.

## Observações

`-1` é tanto um objeto de todos os interiores quanto a resposta para um id que não é um objeto com física. A [A3D_IsValidObject](A3D_IsValidObject-pt-BR) separa os dois casos.

## Relacionadas

- [A3D_SetInterior](A3D_SetInterior-pt-BR): Leva um objeto com física, um objeto estático ou uma zona para outro interior. Um objeto do streamer que o mostra mantém o próprio interior.
- [A3D_GetWorld](A3D_GetWorld-pt-BR): O mundo virtual de um objeto com física.
