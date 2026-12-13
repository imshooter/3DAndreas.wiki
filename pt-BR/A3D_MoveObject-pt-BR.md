[English](A3D_MoveObject) | [Español](A3D_MoveObject-es) | **Português** | [Русский](A3D_MoveObject-ru)

Move um objeto estático ou uma zona em linha reta a uma velocidade, como o `MoveObject` move um objeto, girando no caminho para chegar já com a rotação pedida.

```pawn
native A3D_MoveObject(
    Physic:physicid,
    Float:x,
    Float:y,
    Float:z,
    Float:speed,
    Float:rx = -1000.0,
    Float:ry = -1000.0,
    Float:rz = -1000.0
);
```

## Parâmetros

| Parâmetro | Descrição |
| --- | --- |
| `Physic:physicid` | Objeto estático ou zona a mover. |
| `Float:x` | Posição de destino no eixo X. |
| `Float:y` | Posição de destino no eixo Y. |
| `Float:z` | Posição de destino no eixo Z. |
| `Float:speed` | Velocidade em metros por segundo. |
| `Float:rx` | Rotação a alcançar no eixo X, ou `-1000.0` para manter. O padrão é `-1000.0`. |
| `Float:ry` | Rotação a alcançar no eixo Y, ou `-1000.0` para manter. O padrão é `-1000.0`. |
| `Float:rz` | Rotação a alcançar no eixo Z, ou `-1000.0` para manter. O padrão é `-1000.0`. |

## Retorno

- Os milissegundos que o movimento leva.
- `0` quando o corpo já está lá e pega a rotação na hora, `physicid` não é um objeto estático nem uma zona, ou a velocidade não é maior que zero.

## Observações

O corpo se move como um corpo cinemático: o que está em cima vai junto, o que está no caminho é empurrado, e nada para ele. Use junto com `MoveObject` ou `MoveDynamicObject` e a mesma velocidade para dar colisão a um portão ou a um elevador.

A [A3D_SetPosition](A3D_SetPosition-pt-BR) e a [A3D_SetRotation](A3D_SetRotation-pt-BR) terminam o movimento onde o corpo está, e a [A3D_StopObject](A3D_StopObject-pt-BR) termina sem mover. A [A3D_IsMoving](A3D_IsMoving-pt-BR) é `true` enquanto ele está a caminho, e a [A3D_OnMoved](A3D_OnMoved-pt-BR) é chamada quando ele chega.

## Exemplo

Um elevador que leva caixotes e jogadores até o telhado junto com o objeto dele.

```pawn
new
    gLift,
    Physic:gLiftBody
;

stock CreateLift(Float:x, Float:y, Float:z) {
    gLift = CreateObject(3095, x, y, z, 0.0, 0.0, 0.0);
    gLiftBody = A3D_CreateStaticObject(3095, x, y, z);
}

stock RaiseLift(Float:x, Float:y, Float:z) {
    MoveObject(gLift, x, y, z, 2.0);
    A3D_MoveObject(gLiftBody, x, y, z, 2.0);
}
```

## Relacionadas

- [A3D_StopObject](A3D_StopObject-pt-BR): Termina, onde ele está agora, o movimento que a `A3D_MoveObject` deu a um objeto estático ou a uma zona.
- [A3D_OnMoved](A3D_OnMoved-pt-BR): Um objeto estático ou uma zona chegou ao fim do movimento que a `A3D_MoveObject` deu a ele.
- [A3D_IsMoving](A3D_IsMoving-pt-BR): Se um objeto com física móvel está acordado, ou se um objeto estático ou uma zona está a caminho com a `A3D_MoveObject`.
- [A3D_CreateStaticObject](A3D_CreateStaticObject-pt-BR): Cria um objeto com física que nunca se move, com a forma da colisão de um modelo.
