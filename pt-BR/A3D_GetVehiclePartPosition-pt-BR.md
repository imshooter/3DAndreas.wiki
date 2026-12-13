[English](A3D_GetVehiclePartPosition) | [Español](A3D_GetVehiclePartPosition-es) | **Português** | [Русский](A3D_GetVehiclePartPosition-ru)

Acha onde uma peça de um veículo fica no mundo, como o porta-malas para um jogador abrir ou a tampa do tanque para abastecer.

As peças vêm do tamanho do modelo e dos lugares que o jogo dá para os bancos, as rodas e a tampa do tanque. Os para-choques ficam nas pontas da caixa, na altura que o jogo dá para eles; as portas, nas laterais, na altura dos bancos; e o motorista fica à esquerda.

```pawn
native bool:A3D_GetVehiclePartPosition(vehicleid, A3D_PART:part, &Float:x, &Float:y, &Float:z);
```

## Parâmetros

| Parâmetro | Descrição |
| --- | --- |
| `vehicleid` | Veículo a ler. |
| `A3D_PART:part` | Peça a achar. |
| `&Float:x` | Posição da peça no eixo X. |
| `&Float:y` | Posição no eixo Y. |
| `&Float:z` | Posição no eixo Z. |

## Retorno

- `true` quando a posição foi escrita.
- `false` quando esse veículo não existe ou o modelo dele não tem a peça.

## Observações

Os lugares vêm dos dados que o jogo dá a cada modelo: o tamanho, a posição dos bancos da frente e de trás, das rodas e da tampa do tanque, e a altura dos para-choques. [Peças de veículos](Vehicle-Parts-pt-BR) explica como cada peça é posicionada.

Um modelo sem a peça retorna `false`, como um veículo sem bancos de trás, sem rodas do meio ou sem tampa do tanque.

## Exemplo

Deixa um jogador abastecer só do lado da tampa do tanque.

```pawn
stock bool:IsAtPetrolCap(playerid, vehicleid) {
    new
        Float:x,
        Float:y,
        Float:z
    ;

    if (!A3D_GetVehiclePartPosition(vehicleid, A3D_PART_PETROL_CAP, x, y, z)) {
        return false;
    }

    return GetPlayerDistanceFromPoint(playerid, x, y, z) < 1.5;
}
```

## Relacionadas

- [A3D_GetVehicleOffsetPosition](A3D_GetVehicleOffsetPosition-pt-BR): Acha onde fica no mundo um ponto dado em relação a um veículo, do jeito que ele está e está inclinado agora.
- [A3D_GetVehiclePositionOffset](A3D_GetVehiclePositionOffset-pt-BR): Acha onde um ponto do mundo fica em relação a um veículo, como para saber se um jogador está atrás dele.
