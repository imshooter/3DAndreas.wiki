[English](Vehicle-Parts) | **Español** | [Português](Vehicle-Parts-pt-BR) | [Русский](Vehicle-Parts-ru)

[A3D_GetVehiclePartPosition](A3D_GetVehiclePartPosition-es) encuentra una parte de un vehículo en el mundo. Cada parte sale de lo que el juego da para el modelo con `GetVehicleModelInfo`: el tamaño de su caja, la posición de sus asientos, ruedas y tapa del depósito, y la altura de sus parachoques. Después, el desplazamiento se gira con el vehículo, así que sigue las pendientes y los vuelcos.

Los desplazamientos se miden desde el centro del modelo, con X hacia la derecha del vehículo, Y hacia su frente y Z hacia arriba. El conductor va a la izquierda.

| Parte | Valor | Lugar |
| --- | --- | --- |
| `A3D_PART_FRONT_BUMPER` | `0` | El centro del frente de la caja, a la altura del parachoques delantero |
| `A3D_PART_REAR_BUMPER` | `1` | El centro de la parte trasera de la caja, a la altura del parachoques trasero |
| `A3D_PART_ROOF` | `2` | El centro de la parte de arriba de la caja |
| `A3D_PART_DRIVER_SEAT` | `3` | El asiento delantero izquierdo |
| `A3D_PART_PASSENGER_SEAT` | `4` | El asiento delantero derecho |
| `A3D_PART_DRIVER_DOOR` | `5` | El lado izquierdo de la caja, junto al asiento delantero |
| `A3D_PART_PASSENGER_DOOR` | `6` | El lado derecho de la caja, junto al asiento delantero |
| `A3D_PART_REAR_LEFT_DOOR` | `7` | El lado izquierdo de la caja, junto al asiento trasero |
| `A3D_PART_REAR_RIGHT_DOOR` | `8` | El lado derecho de la caja, junto al asiento trasero |
| `A3D_PART_PETROL_CAP` | `9` | La tapa del depósito |
| `A3D_PART_FRONT_LEFT_WHEEL` | `10` | La rueda delantera izquierda |
| `A3D_PART_FRONT_RIGHT_WHEEL` | `11` | La rueda delantera derecha |
| `A3D_PART_REAR_LEFT_WHEEL` | `12` | La rueda trasera izquierda |
| `A3D_PART_REAR_RIGHT_WHEEL` | `13` | La rueda trasera derecha |
| `A3D_PART_MIDDLE_LEFT_WHEEL` | `14` | La rueda central izquierda, en vehículos de seis ruedas |
| `A3D_PART_MIDDLE_RIGHT_WHEEL` | `15` | La rueda central derecha, en vehículos de seis ruedas |

Una parte que el modelo no tiene, como las puertas traseras de un vehículo sin asientos traseros, hace que la native devuelva `false`.
