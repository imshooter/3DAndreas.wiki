[English](A3D_GetReflection) | [Español](A3D_GetReflection-es) | **Português** | [Русский](A3D_GetReflection-ru)

Acha a direção que algo toma depois de quicar numa superfície, como uma bala que ricocheteia.

```pawn
native bool:A3D_GetReflection(
    Float:directionX,
    Float:directionY,
    Float:directionZ,
    Float:normalX,
    Float:normalY,
    Float:normalZ,
    &Float:x,
    &Float:y,
    &Float:z
);
```

## Parâmetros

| Parâmetro | Descrição |
| --- | --- |
| `Float:directionX` | Direção antes do quique, no eixo X. |
| `Float:directionY` | Direção no eixo Y. |
| `Float:directionZ` | Direção no eixo Z. |
| `Float:normalX` | Normal da superfície no eixo X. |
| `Float:normalY` | Normal no eixo Y. |
| `Float:normalZ` | Normal no eixo Z. |
| `&Float:x` | Direção depois do quique no eixo X, com o mesmo comprimento de antes. |
| `&Float:y` | Direção no eixo Y. |
| `&Float:z` | Direção no eixo Z. |

## Retorno

- `true` quando a direção foi escrita.
- `false` quando a normal não tem comprimento.

## Observações

A direção é espelhada na superfície: a parte ao longo da normal volta e a parte ao longo da superfície continua. O comprimento também continua, então uma velocidade vira a velocidade depois de um quique perfeito.

## Exemplo

Acompanha uma bala que ricocheteia uma vez no mapa.

```pawn
stock bool:GetRicochetEnd(
    Float:x,
    Float:y,
    Float:z,
    Float:directionX,
    Float:directionY,
    Float:directionZ,
    &Float:endX,
    &Float:endY,
    &Float:endZ
) {
    new
        Float:hitX,
        Float:hitY,
        Float:hitZ,
        Float:normalX,
        Float:normalY,
        Float:normalZ,
        Float:bounceX,
        Float:bounceY,
        Float:bounceZ
    ;

    if (!A3D_RayCastNormal(
        x,
        y,
        z,

        x + directionX * 100.0,
        y + directionY * 100.0,
        z + directionZ * 100.0,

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

    A3D_GetReflection(
        directionX,
        directionY,
        directionZ,

        normalX,
        normalY,
        normalZ,

        bounceX,
        bounceY,
        bounceZ
    );

    return A3D_RayCast(
        hitX,
        hitY,
        hitZ,

        hitX + bounceX * 50.0,
        hitY + bounceY * 50.0,
        hitZ + bounceZ * 50.0,

        endX,
        endY,
        endZ
    );
}
```

## Relacionadas

- [A3D_RayCastNormal](A3D_RayCastNormal-pt-BR): Acha a primeira coisa que um segmento acerta e a direção para onde a superfície dela aponta nesse ponto.
- [A3D_GetSurfaceRotation](A3D_GetSurfaceRotation-pt-BR): Acha a rotação que apoia um objeto numa superfície, como um caixote numa rampa.
