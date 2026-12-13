[English](A3D_RemoveBuilding) | **Español** | [Português](A3D_RemoveBuilding-pt-BR) | [Русский](A3D_RemoveBuilding-ru)

Quita los objetos del mapa de un modelo alrededor de un punto, como `RemoveBuildingForPlayer` hace con lo que ven los jugadores.

Se puede quitar solo para un mundo virtual. Los objetos con física que descansan sobre un objeto del mapa quitado se despiertan y caen. Lo quitado sigue así mientras esté cargado el script que lo quitó. Cuando ese script se descarga, como hace un gamemode al reiniciarse, vuelven los objetos del mapa que ningún otro script quitó.

```pawn
native A3D_RemoveBuilding(
    modelid,
    Float:x,
    Float:y,
    Float:z,
    Float:radius,
    worldid = -1,
    interiorid = -1
);
```

## Parámetros

| Parámetro | Descripción | Por defecto |
| --- | --- | --- |
| `modelid` | Modelo que se quita, o `-1` para todos los modelos. |  |
| `Float:x` | Centro en el eje X. |  |
| `Float:y` | Centro en el eje Y. |  |
| `Float:z` | Centro en el eje Z. |  |
| `Float:radius` | Distancia del centro a la posición de los objetos del mapa. |  |
| `worldid` | Mundo virtual en el que se quitan, o `-1` para todos los mundos. | `-1` |
| `interiorid` | Interior IPL de las colocaciones, o `-1` para todos los interiores. | `-1` |

## Devuelve

- La cantidad de objetos del mapa quitados.

## Observaciones

Se quita cada objeto del mapa cuya posición está a menos de `radius` del centro, del modelo indicado o de cualquier modelo con `-1`. El valor de retorno cuenta los que quitó esta llamada, así que un objeto del mapa ya quitado no se vuelve a contar.

- Con `worldid` en `-1`, los objetos del mapa salen de todos los mundos.
- Con un mundo virtual, solo los cuerpos y las consultas de ese mundo dejan de verlos. Llámala una vez para cada mundo que necesite quitarlos.

Se puede quitar en cualquier momento, también con jugadores en el juego. Los objetos con física que descansan sobre un objeto del mapa quitado se despiertan y caen.

El juego sigue mostrando el edificio y haciendo chocar a los jugadores con él hasta que `RemoveBuildingForPlayer` lo quita para ellos, así que llama a las dos. Una llamada recorre los 39.000 objetos del mapa del juego y cuesta cerca de 0,2 milisegundos.

## Ejemplo

Despeja las farolas de una plaza para un escenario, para la física y para los jugadores.

```pawn
public OnGameModeInit() {
    A3D_RemoveBuilding(1226, 1700.0, -2500.0, 13.0, 30.0);

    return 1;
}

public OnPlayerConnect(playerid) {
    RemoveBuildingForPlayer(playerid, 1226, 1700.0, -2500.0, 13.0, 30.0);

    return 1;
}
```

## Relacionado

- [A3D_RestoreBuilding](A3D_RestoreBuilding-es): Devuelve los objetos del mapa quitados con `A3D_RemoveBuilding`.
- [A3D_IsPointInsideMap](A3D_IsPointInsideMap-es): Si un punto está dentro de la colisión del mapa, como un jugador que cayó bajo el suelo o dentro de un modelo cerrado.
- [A3D_CreateStaticObject](A3D_CreateStaticObject-es): Crea un objeto con física que nunca se mueve, con la forma de la colisión de un modelo.
