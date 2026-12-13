[English](A3D_RestoreBuilding) | [Español](A3D_RestoreBuilding-es) | **Português** | [Русский](A3D_RestoreBuilding-ru)

Traz de volta objetos do mapa removidos pela `A3D_RemoveBuilding`.

Restaurar desfaz as remoções de todos os scripts. Restaurar para todos os mundos desfaz toda remoção de um objeto do mapa. Um objeto do mapa removido para todos os mundos só volta quando é restaurado para todos os mundos.

```pawn
native A3D_RestoreBuilding(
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
| `modelid` | Modelo a trazer de volta, ou `-1` para todos os modelos. |  |
| `Float:x` | Centro no eixo X. |  |
| `Float:y` | Centro no eixo Y. |  |
| `Float:z` | Centro no eixo Z. |  |
| `Float:radius` | Distância do centro até a posição dos objetos do mapa. |  |
| `worldid` | Mundo virtual onde eles voltam, ou `-1` para todos os mundos. | `-1` |
| `interiorid` | Interior IPL das colocações, ou `-1` para todos os interiores. | `-1` |

## Retorno

- A quantidade de objetos do mapa trazidos de volta.

## Observações

- Restaurar para todos os mundos, `-1`, desfaz toda remoção dos objetos do mapa encontrados, tanto para todos os mundos quanto para mundos avulsos.
- Restaurar para um mundo desfaz só a remoção desse mundo. Um objeto do mapa removido para todos os mundos continua removido até ser restaurado para todos os mundos.

Objetos com física em volta de um objeto do mapa restaurado acordam, então voltam a encontrar ele.

O jogo não tem como trazer um prédio de volta para um jogador, que continua vendo ele removido até reconectar. Restaurar serve para remoções feitas só para a física, ou para um mundo virtual em que ninguém vai ver o prédio de novo.

## Exemplo

Abre uma parede de um mundo para um evento e fecha quando o evento acaba.

```pawn
#define EVENT_WORLD (7)

stock StartEvent() {
    A3D_RemoveBuilding(-1, 1700.0, -2500.0, 13.0, 5.0, EVENT_WORLD);
}

stock EndEvent() {
    A3D_RestoreBuilding(-1, 1700.0, -2500.0, 13.0, 5.0, EVENT_WORLD);
}
```

## Relacionadas

- [A3D_RemoveBuilding](A3D_RemoveBuilding-pt-BR): Remove os objetos do mapa de um modelo em volta de um ponto, como o `RemoveBuildingForPlayer` faz com o que os jogadores veem.
