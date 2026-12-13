[English](Vehicle-Parts) | [Español](Vehicle-Parts-es) | **Português** | [Русский](Vehicle-Parts-ru)

A [A3D_GetVehiclePartPosition](A3D_GetVehiclePartPosition-pt-BR) acha uma peça de um veículo no mundo. Cada peça vem do que o jogo dá para o modelo com `GetVehicleModelInfo`: o tamanho da caixa, a posição dos bancos, das rodas e da tampa do tanque, e a altura dos para-choques. Depois, o deslocamento gira junto com o veículo, então acompanha rampas e capotagens.

Os deslocamentos são medidos a partir do centro do modelo, com X para a direita do veículo, Y para a frente e Z para cima. O motorista fica à esquerda.

| Peça | Valor | Lugar |
| --- | --- | --- |
| `A3D_PART_FRONT_BUMPER` | `0` | O meio da frente da caixa, na altura do para-choque dianteiro |
| `A3D_PART_REAR_BUMPER` | `1` | O meio da traseira da caixa, na altura do para-choque traseiro |
| `A3D_PART_ROOF` | `2` | O meio do topo da caixa |
| `A3D_PART_DRIVER_SEAT` | `3` | O banco da frente à esquerda |
| `A3D_PART_PASSENGER_SEAT` | `4` | O banco da frente à direita |
| `A3D_PART_DRIVER_DOOR` | `5` | O lado esquerdo da caixa, ao lado do banco da frente |
| `A3D_PART_PASSENGER_DOOR` | `6` | O lado direito da caixa, ao lado do banco da frente |
| `A3D_PART_REAR_LEFT_DOOR` | `7` | O lado esquerdo da caixa, ao lado do banco de trás |
| `A3D_PART_REAR_RIGHT_DOOR` | `8` | O lado direito da caixa, ao lado do banco de trás |
| `A3D_PART_PETROL_CAP` | `9` | A tampa do tanque |
| `A3D_PART_FRONT_LEFT_WHEEL` | `10` | A roda dianteira esquerda |
| `A3D_PART_FRONT_RIGHT_WHEEL` | `11` | A roda dianteira direita |
| `A3D_PART_REAR_LEFT_WHEEL` | `12` | A roda traseira esquerda |
| `A3D_PART_REAR_RIGHT_WHEEL` | `13` | A roda traseira direita |
| `A3D_PART_MIDDLE_LEFT_WHEEL` | `14` | A roda do meio à esquerda, em veículos de seis rodas |
| `A3D_PART_MIDDLE_RIGHT_WHEEL` | `15` | A roda do meio à direita, em veículos de seis rodas |

Uma peça que o modelo não tem, como as portas traseiras de um veículo sem bancos de trás, faz a native retornar `false`.
