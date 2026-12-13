[English](A3D_GetLookRotation) | [Español](A3D_GetLookRotation-es) | **Português** | [Русский](A3D_GetLookRotation-ru)

Acha a rotação que vira a frente de um objeto, o eixo Y dele, para um ponto, como uma câmera ou uma torre.

```pawn
native bool:A3D_GetLookRotation(
    Float:x,
    Float:y,
    Float:z,
    Float:targetX,
    Float:targetY,
    Float:targetZ,
    &Float:rx,
    &Float:ry,
    &Float:rz
);
```

## Parâmetros

| Parâmetro | Descrição |
| --- | --- |
| `Float:x` | Posição do objeto no eixo X. |
| `Float:y` | Posição no eixo Y. |
| `Float:z` | Posição no eixo Z. |
| `Float:targetX` | Ponto para onde olhar, no eixo X. |
| `Float:targetY` | Ponto no eixo Y. |
| `Float:targetZ` | Ponto no eixo Z. |
| `&Float:rx` | Rotação no eixo X. |
| `&Float:ry` | Rotação no eixo Y. |
| `&Float:rz` | Rotação no eixo Z. |

## Retorno

- `true` quando a rotação foi escrita.
- `false` quando os dois pontos são o mesmo.

## Observações

A frente de um objeto é o eixo Y dele, para onde ele aponta sem rotação. O resultado inclina a frente para cima ou para baixo até o ponto e depois gira ela para a direção do ponto, sem rolagem, como uma câmera num suporte gira.

## Exemplo

Uma câmera de segurança que segue um jogador.

```pawn
forward @Camera_Follow(objectid, playerid);
public @Camera_Follow(objectid, playerid) {
    new
        Float:x,
        Float:y,
        Float:z,
        Float:cameraX,
        Float:cameraY,
        Float:cameraZ,
        Float:rx,
        Float:ry,
        Float:rz
    ;

    GetPlayerPos(playerid, x, y, z);
    GetObjectPos(objectid, cameraX, cameraY, cameraZ);

    if (A3D_GetLookRotation(cameraX, cameraY, cameraZ, x, y, z, rx, ry, rz)) {
        SetObjectRot(objectid, rx, ry, rz);
    }

    return 1;
}
```

## Relacionadas

- [A3D_GetSurfaceRotation](A3D_GetSurfaceRotation-pt-BR): Acha a rotação que apoia um objeto numa superfície, como um caixote numa rampa.
- [A3D_GetOffsetRotation](A3D_GetOffsetRotation-pt-BR): Acha a rotação no mundo de algo girado em relação a um objeto, como um objeto preso a outro.
