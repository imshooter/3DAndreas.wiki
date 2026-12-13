[English](A3D_CreateSphere) | [Español](A3D_CreateSphere-es) | **Português** | [Русский](A3D_CreateSphere-ru)

Cria um objeto com física móvel em forma de esfera.

```pawn
native Physic:A3D_CreateSphere(
    modelid,
    Float:radius,
    Float:x,
    Float:y,
    Float:z,
    Float:mass = 1.0,
    worldid = -1,
    interiorid = -1
);
```

## Parâmetros

| Parâmetro | Descrição | Padrão |
| --- | --- | --- |
| `modelid` | Modelo mostrado, ou `-1` para nenhum. |  |
| `Float:radius` | Raio da esfera. |  |
| `Float:x` | Posição no eixo X. |  |
| `Float:y` | Posição no eixo Y. |  |
| `Float:z` | Posição no eixo Z. |  |
| `Float:mass` | Massa em quilos. | `1.0` |
| `worldid` | Mundo virtual em que ela colide, ou `-1` para todos os mundos. | `-1` |
| `interiorid` | Interior a que ela pertence, ou `-1` para todos os interiores. | `-1` |

## Retorno

- O objeto com física.
- `INVALID_PHYSIC_ID` quando o raio não é positivo ou o mundo está cheio.

## Observações

Uma esfera é o corpo mais barato e o único que rola sem balançar. Ela serve para bolas, pedras e qualquer coisa redonda. O modelo só decide o que os jogadores veem, então o tamanho dele deve bater com o raio. A [A3D_GetModelBoundingSphere](A3D_GetModelBoundingSphere-pt-BR) dá o raio de um modelo.

Um modelo `-1` não mostra nada. Essa esfera ainda se move, colide e chama as callbacks, o que faz dela uma sonda ou o corpo de um objeto do streamer passado com a [A3D_AttachDynamicObject](A3D_AttachDynamicObject-pt-BR).

A superfície de uma esfera é `0`, a superfície `DEFAULT`. O resto funciona como na [A3D_CreateObject](A3D_CreateObject-pt-BR).

## Exemplo

Arremessa uma bola de praia para onde a câmera do jogador olha.

```pawn
stock Physic:ThrowBeachBall(playerid) {
    new
        Float:x,
        Float:y,
        Float:z,
        Float:frontX,
        Float:frontY,
        Float:frontZ,
        Physic:ball
    ;

    GetPlayerPos(playerid, x, y, z);
    GetPlayerCameraFrontVector(playerid, frontX, frontY, frontZ);
    ball = A3D_CreateSphere(
        1598,
        0.3,

        x + frontX,
        y + frontY,
        z + 0.6,

        0.5,
        GetPlayerVirtualWorld(playerid)
    );

    if (ball == INVALID_PHYSIC_ID) {
        return INVALID_PHYSIC_ID;
    }

    A3D_SetBounce(ball, 0.8);
    A3D_SetVelocity(ball, frontX * 12.0, frontY * 12.0, frontZ * 12.0 + 2.0);

    return ball;
}
```

## Relacionadas

- [A3D_CreateObject](A3D_CreateObject-pt-BR): Cria um objeto com física móvel com a forma da colisão de um modelo, ou como o `models.json` descreve o modelo.
- [A3D_CreateBox](A3D_CreateBox-pt-BR): Cria um objeto com física móvel em forma de caixa.
- [A3D_GetModelBoundingSphere](A3D_GetModelBoundingSphere-pt-BR): Acha a esfera que contém um modelo, em volta da posição dele.
- [A3D_SetVelocity](A3D_SetVelocity-pt-BR): Define a velocidade de um objeto com física móvel e acorda ele.
- [A3D_SetRollingFriction](A3D_SetRollingFriction-pt-BR): Freia um objeto com física móvel numa quantidade constante, como uma bola rolando no pano.
