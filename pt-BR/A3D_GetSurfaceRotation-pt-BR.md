[English](A3D_GetSurfaceRotation) | [Español](A3D_GetSurfaceRotation-es) | **Português** | [Русский](A3D_GetSurfaceRotation-ru)

Acha a rotação que apoia um objeto numa superfície, como um caixote numa rampa.

Primeiro o objeto gira `heading` em volta do próprio eixo vertical, como ângulo de orientação, e depois o eixo vertical dele acompanha a normal. A `A3D_RayCastNormal` dá a normal de uma superfície.

```pawn
native bool:A3D_GetSurfaceRotation(
    Float:normalX,
    Float:normalY,
    Float:normalZ,
    &Float:rx,
    &Float:ry,
    &Float:rz,
    Float:heading = 0.0
);
```

## Parâmetros

| Parâmetro | Descrição | Padrão |
| --- | --- | --- |
| `Float:normalX` | Normal da superfície no eixo X. |  |
| `Float:normalY` | Normal no eixo Y. |  |
| `Float:normalZ` | Normal no eixo Z. |  |
| `&Float:rx` | Rotação no eixo X. |  |
| `&Float:ry` | Rotação no eixo Y. |  |
| `&Float:rz` | Rotação no eixo Z. |  |
| `Float:heading` | Ângulo de orientação do objeto, em graus. | `0.0` |

## Retorno

- `true` quando a rotação foi escrita.
- `false` quando a normal não tem comprimento.

## Observações

Primeiro o objeto gira `heading` em volta do eixo vertical, como ângulo de orientação, e depois o eixo vertical dele se inclina até a normal pelo caminho mais curto. Num chão plano, o resultado é `0.0`, `0.0` e a orientação. Numa rampa, o objeto se inclina com o chão e continua virado para a orientação o máximo possível.

## Exemplo

Coloca um caixote no chão embaixo de um ponto, inclinado conforme a rampa.

```pawn
stock PlaceCrate(Float:x, Float:y, Float:z, Float:heading) {
    new
        Float:hitX,
        Float:hitY,
        Float:hitZ,
        Float:normalX,
        Float:normalY,
        Float:normalZ,
        Float:rx,
        Float:ry,
        Float:rz
    ;

    if (!A3D_RayCastNormal(
        x,
        y,
        z,

        x,
        y,
        z - 50.0,

        hitX,
        hitY,
        hitZ,

        normalX,
        normalY,
        normalZ,

        .flags = A3D_COLLIDE_MAP
    )) {
        return INVALID_OBJECT_ID;
    }

    A3D_GetSurfaceRotation(normalX, normalY, normalZ, rx, ry, rz, heading);

    return CreateObject(
        1271,

        hitX + normalX * 0.35,
        hitY + normalY * 0.35,
        hitZ + normalZ * 0.35,

        rx,
        ry,
        rz
    );
}
```

## Relacionadas

- [A3D_RayCastNormal](A3D_RayCastNormal-pt-BR): Acha a primeira coisa que um segmento acerta e a direção para onde a superfície dela aponta nesse ponto.
- [A3D_GetLookRotation](A3D_GetLookRotation-pt-BR): Acha a rotação que vira a frente de um objeto, o eixo Y dele, para um ponto, como uma câmera ou uma torre.
- [A3D_SetRotation](A3D_SetRotation-pt-BR): Gira um objeto com física para uma rotação nova na hora.
