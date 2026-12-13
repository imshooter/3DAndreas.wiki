[English](Coming-from-ColAndreas) | [Español](Coming-from-ColAndreas-es) | **Português** | [Русский](Coming-from-ColAndreas-ru)

O 3DAndreas responde as perguntas que o ColAndreas responde, mais rápido e com menos memória, e adiciona física, água, superfícies, jogadores, veículos e atores. Os números estão em [Desempenho](Performance-pt-BR). Nenhum código do ColAndreas é usado. O componente só lê o banco de dados dele como alternativa.

## O que muda

- **Sem chamada de início.** O mapa está pronto quando o servidor inicia. Não existe `CA_Init`.
- **Respostas.** O ColAndreas devolve o modelo acertado, ou `0` se não acertou nada. O 3DAndreas devolve `true` ou `false` e diz o que acertou em `type` e `hitid`, com a superfície em `material`. Veja [Tipos de acerto](Hit-Types-pt-BR).
- **Água.** O ColAndreas para os raios na água como se fosse um modelo sólido, `20000`. O 3DAndreas deixa os raios chegarem ao fundo, a não ser que `A3D_COLLIDE_WATER` esteja nos flags, e aí devolve `A3D_HIT_WATER`.
- **Remoção de prédios.** O `CA_RemoveBuilding` só funciona antes do `CA_Init` e para todos os mundos. A [A3D_RemoveBuilding](A3D_RemoveBuilding-pt-BR) funciona a qualquer momento, para todos os mundos ou para um só, e pode ser desfeita.
- **Jogadores, veículos e atores.** O ColAndreas não enxerga eles. O 3DAndreas enxerga, a não ser que os flags da consulta deixem eles de fora.
- **Quatérnios.** O `CA_EulerToQuat` escreve o `w` por último. A [A3D_EulerToQuaternion](A3D_EulerToQuaternion-pt-BR) escreve primeiro, como o `GetVehicleRotationQuat` faz.
- **Modelos.** O banco de dados tem os modelos do jogo e os que o SA-MP adiciona. Os modelos adicionados pelo servidor não estão nele: o componente lê cada um do arquivo .dff na primeira vez que uma native pede, então não existe `CA_LoadFromDff`.

As alturas batem. Com a água parando os raios, 113 de 120 raios verticais espalhados pelo mapa dão a mesma altura do ColAndreas, e os outros 7 ficam a menos de 5 mm.

## Função por função

| ColAndreas | 3DAndreas |
| --- | --- |
| `CA_Init` | Nada para chamar. |
| `CA_RemoveBuilding` | [A3D_RemoveBuilding](A3D_RemoveBuilding-pt-BR) |
| `CA_RestoreBuilding` | [A3D_RestoreBuilding](A3D_RestoreBuilding-pt-BR) |
| `CA_RayCastLine` | [A3D_RayCast](A3D_RayCast-pt-BR), com `A3D_COLLIDE_MAP` e `A3D_COLLIDE_WATER` para as mesmas respostas. O modelo é o `hitid` quando `type` é `A3D_HIT_MAP`. |
| `CA_RayCastLineID` | [A3D_RayCast](A3D_RayCast-pt-BR). O objeto estático é o `hitid` quando `type` é `A3D_HIT_STATIC`. |
| `CA_RayCastLineExtraID` | [A3D_RayCast](A3D_RayCast-pt-BR), depois [A3D_GetExtra](A3D_GetExtra-pt-BR) no objeto acertado. |
| `CA_RayCastMultiLine` | [A3D_RayCastAll](A3D_RayCastAll-pt-BR). As distâncias saem dos pontos. |
| `CA_RayCastLineNormal` | [A3D_RayCastNormal](A3D_RayCastNormal-pt-BR) |
| `CA_RayCastLineAngle` | [A3D_RayCastNormal](A3D_RayCastNormal-pt-BR), depois [A3D_GetSurfaceRotation](A3D_GetSurfaceRotation-pt-BR). |
| `CA_RayCastReflectionVector` | [A3D_RayCastNormal](A3D_RayCastNormal-pt-BR), depois [A3D_GetReflection](A3D_GetReflection-pt-BR). |
| `CA_RayCastLineEx`, `CA_RayCastLineAngleEx` | [A3D_RayCastNormal](A3D_RayCastNormal-pt-BR), depois [A3D_GetPosition](A3D_GetPosition-pt-BR) e [A3D_GetRotation](A3D_GetRotation-pt-BR) do objeto estático acertado. |
| `CA_ContactTest` | [A3D_IsModelColliding](A3D_IsModelColliding-pt-BR). O modelo conta como a envoltória convexa dele. |
| `CA_EulerToQuat`, `CA_QuatToEuler` | [A3D_EulerToQuaternion](A3D_EulerToQuaternion-pt-BR), [A3D_QuaternionToEuler](A3D_QuaternionToEuler-pt-BR), com `w` primeiro. |
| `CA_GetModelBoundingSphere`, `CA_GetModelBoundingBox` | [A3D_GetModelBoundingSphere](A3D_GetModelBoundingSphere-pt-BR), [A3D_GetModelBoundingBox](A3D_GetModelBoundingBox-pt-BR) |
| `CA_SetObjectExtraID`, `CA_GetObjectExtraID` | [A3D_SetExtra](A3D_SetExtra-pt-BR), [A3D_GetExtra](A3D_GetExtra-pt-BR), com oito posições. |
| `CA_CreateObject` | [A3D_CreateStaticObject](A3D_CreateStaticObject-pt-BR) |
| `CA_DestroyObject` | [A3D_DestroyObject](A3D_DestroyObject-pt-BR) |
| `CA_IsValidObject` | [A3D_IsValidObject](A3D_IsValidObject-pt-BR) |
| `CA_SetObjectPos`, `CA_SetObjectRot` | [A3D_SetPosition](A3D_SetPosition-pt-BR), [A3D_SetRotation](A3D_SetRotation-pt-BR) |
| `CA_CreateObject_DC` e os outros stocks `_DC` | `CreateDynamicObject` e [A3D_CreateStaticObject](A3D_CreateStaticObject-pt-BR) no mesmo lugar. |
| `CA_LoadFromDff` | Nada para chamar. Os modelos personalizados são lidos dos arquivos .dff. |
| `CA_FindZ_For2DCoord` | [A3D_FindGround](A3D_FindGround-pt-BR) a partir de `700.0` com `depth` de `1700.0`. |
| `CA_IsPlayerOnSurface` | [A3D_FindGround](A3D_FindGround-pt-BR) embaixo do jogador, comparado com a altura dele. |
| `CA_IsPlayerInWater` | [A3D_IsPointInWater](A3D_IsPointInWater-pt-BR) na posição do jogador. |
| `CA_IsPlayerNearWater`, `CA_IsPlayerFacingWater` | [A3D_RayCast](A3D_RayCast-pt-BR) com `A3D_COLLIDE_WATER`, em volta ou na frente do jogador. |
| `CA_IsPlayerBlocked` | [A3D_SweepSphere](A3D_SweepSphere-pt-BR) na frente do jogador. |
| `CA_GetRoomHeight` | [A3D_RayCast](A3D_RayCast-pt-BR) para cima e [A3D_FindGround](A3D_FindGround-pt-BR) para baixo. |
| `CA_RayCastExplode`, `CA_GetRoomCenter` | Um loop de [A3D_RayCast](A3D_RayCast-pt-BR). |
| `CA_RemoveBarriers`, `CA_RemoveBreakableBuildings` | [A3D_RemoveBuilding](A3D_RemoveBuilding-pt-BR) para cada modelo. |

## Um banco de dados do ColAndreas

Um servidor que só tem o `scriptfiles/colandreas/ColAndreas.cadb` continua iniciando, e o componente lê esse arquivo quando o `world.db` não existe. Os acertos então vêm sem superfície e não há água. [Banco de dados do mapa](Map-Database-pt-BR) explica como montar o `world.db`.
