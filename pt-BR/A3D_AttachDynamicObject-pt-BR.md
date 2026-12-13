[English](A3D_AttachDynamicObject) | [Español](A3D_AttachDynamicObject-es) | **Português** | [Русский](A3D_AttachDynamicObject-ru)

Mostra um objeto com física móvel com um objeto do streamer em vez de um objeto global.

O objeto global é destruído, e daí em diante o componente move o objeto do streamer.

```pawn
native bool:A3D_AttachDynamicObject(Physic:physicid, objectid);
```

## Parâmetros

| Parâmetro | Descrição |
| --- | --- |
| `Physic:physicid` | Objeto com física a mostrar. |
| `objectid` | Objeto do streamer que segue ele. |

## Retorno

- `true` quando o objeto do streamer passa a seguir ele.
- `false` quando `physicid` não é um objeto com física móvel.

## Observações

Um objeto do streamer pode ficar restrito a um mundo virtual, a um interior ou a alguns jogadores, e o streamer só envia ele para os jogadores por perto. Ele serve para objetos com física em muitos mundos e em grande quantidade.

O include move o objeto do streamer pela `@A3D_MoveDynamicObject`, uma public que ele declara quando é incluído depois do `streamer.inc`. O componente chama essa public no script que criou o objeto com física, então crie o objeto do streamer nesse mesmo script.

O objeto global do objeto com física, se havia um, é destruído. O componente nunca destrói o objeto do streamer. Destrua você mesmo quando o objeto com física sumir, por exemplo com um id guardado pela [A3D_SetExtra](A3D_SetExtra-pt-BR).

## Exemplo

Uma bola que só os jogadores de um mundo virtual veem.

```pawn
#include <open.mp>
#include <streamer>
#include <3DAndreas>

#define BALL_STREAMER_OBJECT (0)

stock Physic:CreateWorldBall(Float:x, Float:y, Float:z, worldid) {
    new
        Physic:ball = A3D_CreateSphere(-1, 0.3, x, y, z, 0.5, worldid),
        objectid
    ;

    if (ball == INVALID_PHYSIC_ID) {
        return INVALID_PHYSIC_ID;
    }

    objectid = CreateDynamicObject(1598, x, y, z, 0.0, 0.0, 0.0, worldid);
    A3D_AttachDynamicObject(ball, objectid);
    A3D_SetExtra(ball, BALL_STREAMER_OBJECT, objectid);

    return ball;
}

stock DestroyWorldBall(Physic:ball) {
    DestroyDynamicObject(A3D_GetExtra(ball, BALL_STREAMER_OBJECT));
    A3D_DestroyObject(ball);
}

main() {}
```

## Relacionadas

- [A3D_GetObjectID](A3D_GetObjectID-pt-BR): O objeto global que mostra um objeto com física.
- [A3D_SetWorld](A3D_SetWorld-pt-BR): Leva um objeto com física, um objeto estático ou uma zona para outro mundo virtual.
- [A3D_SetSyncError](A3D_SetSyncError-pt-BR): Define o quanto o objeto que os jogadores veem pode se afastar do corpo antes de um novo movimento ser enviado.
- [A3D_DestroyObject](A3D_DestroyObject-pt-BR): Destrói um objeto com física, um objeto estático ou uma zona, e o objeto global que o mostra.
