[English](A3D_SweepModel) | [Español](A3D_SweepModel-es) | **Português** | [Русский](A3D_SweepModel-ru)

Move um modelo, do jeito que o jogo desenha, ao longo de um segmento e acha onde ele encosta em algo primeiro, como um item abaixado até ficar apoiado numa mesa ou no chão.

```pawn
native bool:A3D_SweepModel(
    modelid,
    Float:startX,
    Float:startY,
    Float:startZ,
    Float:endX,
    Float:endY,
    Float:endZ,
    Float:rx,
    Float:ry,
    Float:rz,
    &Float:x,
    &Float:y,
    &Float:z,
    &A3D_HIT:type = A3D_HIT_MAP,
    &hitid = 0,
    &material = 0,
    worldid = -1,
    A3D_COLLIDE:flags = A3D_COLLIDE_ALL,
    interiorid = -1
);
```

## Parâmetros

| Parâmetro | Descrição | Padrão |
| --- | --- | --- |
| `modelid` | Modelo a mover, incluindo modelos personalizados. |  |
| `Float:startX` | Início da posição dele no eixo X. |  |
| `Float:startY` | Início no eixo Y. |  |
| `Float:startZ` | Início no eixo Z. |  |
| `Float:endX` | Fim da posição dele no eixo X. |  |
| `Float:endY` | Fim no eixo Y. |  |
| `Float:endZ` | Fim no eixo Z. |  |
| `Float:rx` | Rotação do modelo no eixo X. |  |
| `Float:ry` | Rotação do modelo no eixo Y. |  |
| `Float:rz` | Rotação do modelo no eixo Z. |  |
| `&Float:x` | Posição onde ele para no eixo X, ou o fim quando não encosta em nada. |  |
| `&Float:y` | Posição no eixo Y. |  |
| `&Float:z` | Posição no eixo Z. |  |
| `&A3D_HIT:type` | No que ele encostou. | `A3D_HIT_MAP` |
| `&hitid` | Modelo do objeto do mapa, ou o objeto com física, objeto estático, jogador, veículo ou ator tocado. | `0` |
| `&material` | Superfície do jogo tocada, veja a `A3D_GetMaterialName`. | `0` |
| `worldid` | Mundo virtual onde procurar, ou `-1` para todos os mundos. | `-1` |
| `A3D_COLLIDE:flags` | No que o modelo pode encostar. | `A3D_COLLIDE_ALL` |
| `interiorid` | Interior a que se aplica, ou `-1` para todos os interiores. | `-1` |

## Retorno

- `true` quando o modelo encostou em algo.
- `false` quando ele chegou ao fim, o banco de dados não sabe como o modelo é desenhado ou a rotação não é finita.

## Observações

O modelo é a envoltória convexa do que o arquivo .dff dele desenha, girada pela rotação, como a [A3D_GetModelVisualBox](A3D_GetModelVisualBox-pt-BR) lê. Enquanto a [A3D_SweepSphere](A3D_SweepSphere-pt-BR) move uma bola, esta native move a forma que o jogador vê, então um item para com o próprio canto encostado numa parede e fica apoiado na borda de uma mesa da qual ele passa. Quando não encosta em nada, o fim do segmento é escrito e a native retorna `false`, então o ponto sempre pode ser usado. Ela não encosta na água.

Um modelo que começa dentro de algo para onde começa. Algo em que ele só encosta sem estar no caminho dele, como uma parede pela qual ele desce ou um piso do qual ele sobe, não para ele. Assim, uma varredura para a frente que termina encostada numa parede pode ser seguida de uma varredura para baixo rente a ela.

Duas varreduras colocam um item na frente de um jogador. A primeira, para a frente a partir das mãos, para o item antes das paredes e das mesas da altura das mãos. A segunda, para baixo, apoia ele no que estiver embaixo da forma inteira dele. Cada uma leva de 0,5 a 5,5 microssegundos; o máximo é no centro de Los Santos, onde o mapa é mais denso.

## Exemplo

Coloca uma arma na frente de um jogador, primeiro para a frente a partir das mãos e depois para baixo.

```pawn
#define GUN_MODEL                       (355)
#define DROP_DISTANCE                   (0.85)
#define HAND_HEIGHT                     (0.2)
#define DROP_DEPTH                      (3.0)

stock PutGunDown(playerid) {
    new
        Float:x,
        Float:y,
        Float:z,
        Float:angle,
        Float:rx,
        Float:ry,
        Float:rz
    ;

    GetPlayerPos(playerid, x, y, z);
    GetPlayerFacingAngle(playerid, angle);

    if (!A3D_GetModelRestRotation(GUN_MODEL, 90.0, 0.0, angle, rx, ry, rz)) {
        return INVALID_OBJECT_ID;
    }

    new const
        Float:handZ = z + HAND_HEIGHT,
        Float:frontX = x + DROP_DISTANCE * floatsin(-angle, degrees),
        Float:frontY = y + DROP_DISTANCE * floatcos(-angle, degrees)
    ;

    new
        Float:reachX,
        Float:reachY,
        Float:reachZ,
        Float:restX,
        Float:restY,
        Float:restZ
    ;

    A3D_SweepModel(
        GUN_MODEL, x, y, handZ,
        frontX, frontY, handZ,
        rx, ry, rz,
        reachX, reachY, reachZ,
        .flags = A3D_COLLIDE_MAP | A3D_COLLIDE_STATIC
    );

    new const bool:rests = A3D_SweepModel(
        GUN_MODEL, reachX, reachY, handZ,
        reachX, reachY, handZ - DROP_DEPTH,
        rx, ry, rz,
        restX, restY, restZ,
        .flags = A3D_COLLIDE_MAP | A3D_COLLIDE_STATIC
    );

    if (!rests) {
        return INVALID_OBJECT_ID;
    }

    return CreateObject(GUN_MODEL, restX, restY, restZ, rx, ry, rz);
}
```

## Relacionadas

- [A3D_SweepSphere](A3D_SweepSphere-pt-BR): Move uma esfera ao longo de um segmento e acha onde ela encosta em algo primeiro.
- [A3D_GetModelRestRotation](A3D_GetModelRestRotation-pt-BR): Acha como um modelo, do jeito que o jogo desenha, fica apoiado num chão plano quando é colocado ali com uma rotação, como uma arma deitada de lado que fica deitada ao longo do comprimento.
- [A3D_GetModelVisualBox](A3D_GetModelVisualBox-pt-BR): Acha a caixa que contém um modelo do jeito que o jogo desenha, em volta da posição dele.
