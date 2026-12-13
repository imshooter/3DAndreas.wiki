[English](A3D_OnMoved) | [Español](A3D_OnMoved-es) | **Português** | [Русский](A3D_OnMoved-ru)

Um objeto estático ou uma zona chegou ao fim do movimento que a `A3D_MoveObject` deu a ele.

```pawn
public A3D_OnMoved(Physic:physicid)
```

## Parâmetros

| Parâmetro | Descrição |
| --- | --- |
| `Physic:physicid` | Objeto estático ou zona que chegou. |

## Observações

O corpo fica exatamente onde o movimento termina, com a rotação dele. Um movimento encerrado pela [A3D_StopObject](A3D_StopObject-pt-BR), pela [A3D_SetPosition](A3D_SetPosition-pt-BR) ou pela [A3D_SetRotation](A3D_SetRotation-pt-BR) não chama a callback.

Ela é chamada no script que criou o corpo.

## Exemplo

Manda um elevador de volta para baixo assim que ele chega no telhado.

```pawn
new
    gLift,
    Physic:gLiftBody,
    Float:gLiftX,
    Float:gLiftY,
    Float:gLiftZ
;

public A3D_OnMoved(Physic:physicid) {
    if (physicid == gLiftBody) {
        MoveObject(gLift, gLiftX, gLiftY, gLiftZ, 2.0);
        A3D_MoveObject(gLiftBody, gLiftX, gLiftY, gLiftZ, 2.0);
    }

    return 1;
}
```

## Relacionadas

- [A3D_MoveObject](A3D_MoveObject-pt-BR): Move um objeto estático ou uma zona em linha reta a uma velocidade, como o `MoveObject` move um objeto, girando no caminho para chegar já com a rotação pedida.
- [A3D_StopObject](A3D_StopObject-pt-BR): Termina, onde ele está agora, o movimento que a `A3D_MoveObject` deu a um objeto estático ou a uma zona.
