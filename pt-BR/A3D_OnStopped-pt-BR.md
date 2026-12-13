[English](A3D_OnStopped) | [Español](A3D_OnStopped-es) | **Português** | [Русский](A3D_OnStopped-ru)

Um objeto com física móvel parou, ou caiu abaixo de `3dandreas.floor` e foi parado ali.

```pawn
public A3D_OnStopped(Physic:physicid, Float:x, Float:y, Float:z)
```

## Parâmetros

| Parâmetro | Descrição |
| --- | --- |
| `Physic:physicid` | Objeto com física que parou. |
| `Float:x` | Posição no eixo X. |
| `Float:y` | Posição no eixo Y. |
| `Float:z` | Posição no eixo Z. |

## Observações

Um objeto para quando se moveu menos de uns três centímetros por segundo durante meio segundo, e dorme. Na hora da chamada, o objeto que os jogadores veem já está exatamente onde o corpo parou. A callback vem de novo cada vez que o objeto para depois de acordar.

Um objeto que cai abaixo de `3dandreas.floor` é parado ali e também chama a callback, o que pega o que cai pelo mapa ou pela borda dele. Veja [Configuração](Configuration-pt-BR).

Ela é chamada no script que criou o objeto, e é seguro destruir o objeto dentro dela.

## Exemplo

Destrói o que caiu para fora do mundo.

```pawn
public A3D_OnStopped(Physic:physicid, Float:x, Float:y, Float:z) {
    if (z < -50.0) {
        A3D_DestroyObject(physicid);
    }

    return 1;
}
```

## Relacionadas

- [A3D_IsMoving](A3D_IsMoving-pt-BR): Se um objeto com física móvel está acordado, ou se um objeto estático ou uma zona está a caminho com a `A3D_MoveObject`.
- [A3D_OnCollided](A3D_OnCollided-pt-BR): Um objeto com física móvel bateu em algo mais rápido que a velocidade de colisão dele.
- [A3D_DestroyObject](A3D_DestroyObject-pt-BR): Destrói um objeto com física, um objeto estático ou uma zona, e o objeto global que o mostra.
