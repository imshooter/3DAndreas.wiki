[English](A3D_RemoveBuilding) | [Español](A3D_RemoveBuilding-es) | **Português** | [Русский](A3D_RemoveBuilding-ru)

Remove os objetos do mapa de um modelo em volta de um ponto, como o `RemoveBuildingForPlayer` faz com o que os jogadores veem.

A remoção pode valer para um mundo virtual só. Objetos com física apoiados num objeto do mapa removido acordam e caem. Uma remoção dura enquanto o script que a fez estiver carregado. Quando esse script é descarregado, como um gamemode num reinício, os objetos do mapa que nenhum outro script removeu voltam.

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

## Parâmetros

| Parâmetro | Descrição | Padrão |
| --- | --- | --- |
| `modelid` | Modelo a remover, ou `-1` para todos os modelos. |  |
| `Float:x` | Centro no eixo X. |  |
| `Float:y` | Centro no eixo Y. |  |
| `Float:z` | Centro no eixo Z. |  |
| `Float:radius` | Distância do centro até a posição dos objetos do mapa. |  |
| `worldid` | Mundo virtual onde eles são removidos, ou `-1` para todos os mundos. | `-1` |
| `interiorid` | Interior IPL das colocações, ou `-1` para todos os interiores. | `-1` |

## Retorno

- A quantidade de objetos do mapa removidos.

## Observações

Todo objeto do mapa cuja posição fica a menos de `radius` do centro é removido, do modelo dado ou de qualquer modelo com `-1`. O valor de retorno conta os removidos por esta chamada, então um objeto do mapa já removido não é contado de novo.

- Com `worldid` em `-1`, os objetos do mapa saem de todos os mundos.
- Com um mundo virtual, só os corpos e as consultas desse mundo deixam de ver eles. Chame uma vez para cada mundo que precisa da remoção.

As remoções funcionam a qualquer momento, inclusive com jogadores no jogo. Objetos com física apoiados num objeto do mapa removido acordam e caem.

O jogo continua mostrando o prédio e fazendo os jogadores colidirem com ele até o `RemoveBuildingForPlayer` remover para eles, então chame os dois. Uma chamada percorre os 39.000 objetos do mapa do jogo e custa cerca de 0,2 milissegundo.

## Exemplo

Tira os postes de uma praça para um palco, para a física e para os jogadores.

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

## Relacionadas

- [A3D_RestoreBuilding](A3D_RestoreBuilding-pt-BR): Traz de volta objetos do mapa removidos pela `A3D_RemoveBuilding`.
- [A3D_IsPointInsideMap](A3D_IsPointInsideMap-pt-BR): Se um ponto está dentro da colisão do mapa, como um jogador que caiu embaixo do chão ou dentro de um modelo fechado.
- [A3D_CreateStaticObject](A3D_CreateStaticObject-pt-BR): Cria um objeto com física que nunca se move, com a forma da colisão de um modelo.
