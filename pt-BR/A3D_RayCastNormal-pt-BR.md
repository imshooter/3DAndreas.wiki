[English](A3D_RayCastNormal) | [Español](A3D_RayCastNormal-es) | **Português** | [Русский](A3D_RayCastNormal-ru)

Acha a primeira coisa que um segmento acerta e a direção para onde a superfície dela aponta nesse ponto.

A normal aponta para o início do segmento. Um piso plano dá `0.0`, `0.0`, `1.0`.

```pawn
native bool:A3D_RayCastNormal(
    Float:startX,
    Float:startY,
    Float:startZ,
    Float:endX,
    Float:endY,
    Float:endZ,
    &Float:x,
    &Float:y,
    &Float:z,
    &Float:normalX,
    &Float:normalY,
    &Float:normalZ,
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
| `Float:startX` | Início do segmento no eixo X. |  |
| `Float:startY` | Início no eixo Y. |  |
| `Float:startZ` | Início no eixo Z. |  |
| `Float:endX` | Fim do segmento no eixo X. |  |
| `Float:endY` | Fim no eixo Y. |  |
| `Float:endZ` | Fim no eixo Z. |  |
| `&Float:x` | Ponto acertado no eixo X. |  |
| `&Float:y` | Ponto acertado no eixo Y. |  |
| `&Float:z` | Ponto acertado no eixo Z. |  |
| `&Float:normalX` | Normal da superfície no eixo X. |  |
| `&Float:normalY` | Normal no eixo Y. |  |
| `&Float:normalZ` | Normal no eixo Z. |  |
| `&A3D_HIT:type` | O que foi acertado. | `A3D_HIT_MAP` |
| `&hitid` | Modelo do objeto do mapa, ou o objeto com física, objeto estático, jogador, veículo ou ator acertado. | `0` |
| `&material` | Superfície do jogo acertada, veja a `A3D_GetMaterialName`. | `0` |
| `worldid` | Mundo virtual onde procurar, ou `-1` para todos os mundos. | `-1` |
| `A3D_COLLIDE:flags` | O que o segmento pode acertar. | `A3D_COLLIDE_ALL` |
| `interiorid` | Interior a que se aplica, ou `-1` para todos os interiores. | `-1` |

## Retorno

- `true` quando algo foi acertado.
- `false` quando o segmento está livre.

## Observações

A normal tem um metro de comprimento e aponta para o início do segmento, seja qual for o lado da face acertado. Um piso dá `0.0`, `0.0`, `1.0`, e uma parede, uma normal sem parte Z. A água dá `0.0`, `0.0`, `1.0`, ou `-1.0` para um raio que sobe até ela.

O resto funciona como na [A3D_RayCast](A3D_RayCast-pt-BR).

## Exemplo

Diz se o chão embaixo de um jogador é íngreme demais para ficar em pé.

```pawn
stock bool:IsOnSteepGround(playerid) {
    new
        Float:x,
        Float:y,
        Float:z,
        Float:hitX,
        Float:hitY,
        Float:hitZ,
        Float:normalX,
        Float:normalY,
        Float:normalZ
    ;

    GetPlayerPos(playerid, x, y, z);

    if (!A3D_RayCastNormal(
        x,
        y,
        z,

        x,
        y,
        z - 3.0,

        hitX,
        hitY,
        hitZ,

        normalX,
        normalY,
        normalZ,

        .flags = A3D_COLLIDE_MAP
    )) {
        return false;
    }

    return normalZ < 0.7;
}
```

## Relacionadas

- [A3D_RayCast](A3D_RayCast-pt-BR): Acha a primeira coisa que um segmento entre dois pontos acerta.
- [A3D_GetSurfaceRotation](A3D_GetSurfaceRotation-pt-BR): Acha a rotação que apoia um objeto numa superfície, como um caixote numa rampa.
- [A3D_GetReflection](A3D_GetReflection-pt-BR): Acha a direção que algo toma depois de quicar numa superfície, como uma bala que ricocheteia.
