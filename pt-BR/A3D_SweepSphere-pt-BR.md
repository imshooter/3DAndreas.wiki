[English](A3D_SweepSphere) | [Español](A3D_SweepSphere-es) | **Português** | [Русский](A3D_SweepSphere-ru)

Move uma esfera ao longo de um segmento e acha onde ela encosta em algo primeiro.

Como a `A3D_RayCast`, mas para algo com tamanho: uma câmera que não pode entrar nas paredes, ou o lugar onde um objeto arremessado pararia.

```pawn
native bool:A3D_SweepSphere(
    Float:radius,
    Float:startX,
    Float:startY,
    Float:startZ,
    Float:endX,
    Float:endY,
    Float:endZ,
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
| `Float:radius` | Raio da esfera. |  |
| `Float:startX` | Início do centro dela no eixo X. |  |
| `Float:startY` | Início no eixo Y. |  |
| `Float:startZ` | Início no eixo Z. |  |
| `Float:endX` | Fim do centro dela no eixo X. |  |
| `Float:endY` | Fim no eixo Y. |  |
| `Float:endZ` | Fim no eixo Z. |  |
| `&Float:x` | Centro onde ela para no eixo X, ou o fim quando não encosta em nada. |  |
| `&Float:y` | Centro no eixo Y. |  |
| `&Float:z` | Centro no eixo Z. |  |
| `&A3D_HIT:type` | No que ela encostou. | `A3D_HIT_MAP` |
| `&hitid` | Modelo do objeto do mapa, ou o objeto com física, objeto estático, jogador, veículo ou ator tocado. | `0` |
| `&material` | Superfície do jogo tocada, veja a `A3D_GetMaterialName`. | `0` |
| `worldid` | Mundo virtual onde procurar, ou `-1` para todos os mundos. | `-1` |
| `A3D_COLLIDE:flags` | No que a esfera pode encostar. | `A3D_COLLIDE_ALL` |
| `interiorid` | Interior a que se aplica, ou `-1` para todos os interiores. | `-1` |

## Retorno

- `true` quando a esfera encostou em algo.
- `false` quando ela chegou ao fim ou o raio não é positivo.

## Observações

Um raio não tem espessura e passa por vãos onde um objeto de verdade não caberia. Uma varredura move uma esfera inteira ao longo do segmento e para no primeiro toque, com `x`, `y` e `z` no centro dela nesse momento. Quando não encosta em nada, o fim do segmento é escrito e a native retorna `false`, então o ponto sempre pode ser usado.

Com `A3D_COLLIDE_WATER`, a varredura também para onde o centro chega na superfície da água. O resto funciona como na [A3D_RayCast](A3D_RayCast-pt-BR).

## Exemplo

Coloca uma câmera atrás de um jogador sem deixar ela entrar numa parede.

```pawn
stock SetCameraBehind(playerid, Float:distance) {
    new
        Float:x,
        Float:y,
        Float:z,
        Float:angle,
        Float:cameraX,
        Float:cameraY,
        Float:cameraZ
    ;

    GetPlayerPos(playerid, x, y, z);
    GetPlayerFacingAngle(playerid, angle);
    A3D_SweepSphere(
        0.3,

        x,
        y,
        z + 0.8,

        x + distance * floatsin(angle, degrees),
        y - distance * floatcos(angle, degrees),
        z + 1.5,

        cameraX,
        cameraY,
        cameraZ,

        .worldid = GetPlayerVirtualWorld(playerid),
        .flags = A3D_COLLIDE_MAP | A3D_COLLIDE_STATIC
    );
    SetPlayerCameraPos(playerid, cameraX, cameraY, cameraZ);
    SetPlayerCameraLookAt(playerid, x, y, z + 0.8);
}
```

## Relacionadas

- [A3D_RayCast](A3D_RayCast-pt-BR): Acha a primeira coisa que um segmento entre dois pontos acerta.
- [A3D_OverlapSphere](A3D_OverlapSphere-pt-BR): Acha tudo o que uma esfera sobrepõe.
- [A3D_PredictTrajectory](A3D_PredictTrajectory-pt-BR): Acompanha algo arremessado, como uma granada, e acha onde ele cai primeiro.
