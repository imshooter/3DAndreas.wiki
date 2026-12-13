[English](A3D_GetModelBoundingSphere) | [Español](A3D_GetModelBoundingSphere-es) | **Português** | [Русский](A3D_GetModelBoundingSphere-ru)

Acha a esfera que contém um modelo, em volta da posição dele.

```pawn
native bool:A3D_GetModelBoundingSphere(modelid, &Float:x, &Float:y, &Float:z, &Float:radius);
```

## Parâmetros

| Parâmetro | Descrição |
| --- | --- |
| `modelid` | Modelo a ler. |
| `&Float:x` | Centro no eixo X. |
| `&Float:y` | Centro no eixo Y. |
| `&Float:z` | Centro no eixo Z. |
| `&Float:radius` | Raio da esfera. |

## Retorno

- `true` quando a esfera foi escrita.
- `false` quando o banco de dados não conhece o modelo.

## Observações

O centro é um deslocamento a partir da origem do modelo, como na [A3D_GetModelBoundingBox](A3D_GetModelBoundingBox-pt-BR). A esfera contém o modelo inteiro, então para um modelo redondo o raio dela serve para a [A3D_CreateSphere](A3D_CreateSphere-pt-BR).

## Exemplo

```pawn
stock Physic:CreateModelSphere(modelid, Float:x, Float:y, Float:z, Float:mass) {
    new
        Float:centreX,
        Float:centreY,
        Float:centreZ,
        Float:radius
    ;

    if (!A3D_GetModelBoundingSphere(modelid, centreX, centreY, centreZ, radius)) {
        return INVALID_PHYSIC_ID;
    }

    return A3D_CreateSphere(modelid, radius, x, y, z, mass);
}
```

## Relacionadas

- [A3D_GetModelBoundingBox](A3D_GetModelBoundingBox-pt-BR): Acha a caixa que contém um modelo, em volta da posição dele.
- [A3D_CreateSphere](A3D_CreateSphere-pt-BR): Cria um objeto com física móvel em forma de esfera.
