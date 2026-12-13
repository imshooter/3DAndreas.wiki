[English](A3D_WalkRayCast) | [Español](A3D_WalkRayCast-es) | **Português** | [Русский](A3D_WalkRayCast-ru)

Acha onde uma caminhada em linha reta entre dois pontos é barrada por uma parede, um prédio, uma beirada ou a água.

A caminhada segue o chão, subindo e descendo rampas e escadas. Um início fora da malha para a caminhada onde ela começa.

```pawn
native bool:A3D_WalkRayCast(
    Float:fromX,
    Float:fromY,
    Float:fromZ,
    Float:toX,
    Float:toY,
    Float:toZ,
    &Float:x = 0.0,
    &Float:y = 0.0,
    &Float:z = 0.0
);
```

## Parâmetros

| Parâmetro | Descrição | Padrão |
| --- | --- | --- |
| `Float:fromX` | Início no eixo X. |  |
| `Float:fromY` | Início no eixo Y. |  |
| `Float:fromZ` | Início no eixo Z. |  |
| `Float:toX` | Fim no eixo X. |  |
| `Float:toY` | Fim no eixo Y. |  |
| `Float:toZ` | Fim no eixo Z. |  |
| `&Float:x` | Onde a caminhada para, no eixo X. | `0.0` |
| `&Float:y` | Onde a caminhada para, no eixo Y. | `0.0` |
| `&Float:z` | Onde a caminhada para, no eixo Z. | `0.0` |

## Retorno

- `true` quando a caminhada é barrada.
- `false` quando o caminho está livre.

## Observações

Diferente da [A3D_IsLineOfSight](A3D_IsLineOfSight-pt-BR), a caminhada segue o piso. Uma parede, uma cerca, um degrau de mais de 45 centímetros, uma queda ou água funda barram ela, e um vão embaixo de uma cerca ou uma janela não deixa ela passar. Só importa onde o fim fica sobre o piso, não a altura dele.

## Exemplo

Se um jogador consegue correr até outro em linha reta.

```pawn
stock bool:CanRunStraightTo(playerid, targetid) {
    new
        Float:x,
        Float:y,
        Float:z,
        Float:targetX,
        Float:targetY,
        Float:targetZ
    ;

    GetPlayerPos(playerid, x, y, z);
    GetPlayerPos(targetid, targetX, targetY, targetZ);

    return !A3D_WalkRayCast(x, y, z, targetX, targetY, targetZ);
}
```

## Relacionadas

- [A3D_IsLineOfSight](A3D_IsLineOfSight-pt-BR): Se não há nada entre dois pontos.
- [A3D_GetNearestWalkPoint](A3D_GetNearestWalkPoint-pt-BR): Acha o ponto mais próximo da malha de navegação, onde um pedestre pode ficar em pé.
