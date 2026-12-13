[English](A3D_StopObject) | [Español](A3D_StopObject-es) | **Português** | [Русский](A3D_StopObject-ru)

Termina, onde ele está agora, o movimento que a `A3D_MoveObject` deu a um objeto estático ou a uma zona.

```pawn
native bool:A3D_StopObject(Physic:physicid);
```

## Parâmetros

| Parâmetro | Descrição |
| --- | --- |
| `Physic:physicid` | Objeto estático ou zona a parar. |

## Retorno

- `true` quando ele estava se movendo.
- `false` quando não estava.

## Observações

O corpo fica onde o movimento o deixou, e a [A3D_OnMoved](A3D_OnMoved-pt-BR) não é chamada. O que estava em cima dele deixa de ir junto.

## Exemplo

Para um portão no meio do caminho junto com o objeto dele.

```pawn
stock StopGate(gate, Physic:gateBody) {
    StopObject(gate);
    A3D_StopObject(gateBody);
}
```

## Relacionadas

- [A3D_MoveObject](A3D_MoveObject-pt-BR): Move um objeto estático ou uma zona em linha reta a uma velocidade, como o `MoveObject` move um objeto, girando no caminho para chegar já com a rotação pedida.
- [A3D_IsMoving](A3D_IsMoving-pt-BR): Se um objeto com física móvel está acordado, ou se um objeto estático ou uma zona está a caminho com a `A3D_MoveObject`.
