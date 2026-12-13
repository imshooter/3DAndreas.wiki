[English](A3D_IsWalkMeshLoaded) | [Español](A3D_IsWalkMeshLoaded-es) | **Português** | [Русский](A3D_IsWalkMeshLoaded-ru)

Se a malha de navegação foi lida. Uma chamada feita enquanto o servidor inicia espera por ela.

```pawn
native bool:A3D_IsWalkMeshLoaded();
```

## Observações

A malha é lida numa thread própria quando o servidor inicia, em cerca de meio segundo, e uma chamada feita antes disso espera por ela. `false` quer dizer que não existe `navmesh.db` ou que ele não pôde ser lido. O log do servidor diz qual dos dois quando as rotas ficam prontas. Veja [Malha de navegação](Navigation-Mesh-pt-BR).

## Exemplo

```pawn
public OnGameModeInit() {
    if (!A3D_IsWalkMeshLoaded()) {
        print("Walks keep to the paths, as there is no navigation mesh.");
    }

    return 1;
}
```

## Relacionadas

- [A3D_GetNearestWalkPoint](A3D_GetNearestWalkPoint-pt-BR): Acha o ponto mais próximo da malha de navegação, onde um pedestre pode ficar em pé.
- [A3D_FindRoute](A3D_FindRoute-pt-BR): Acha a melhor rota entre dois pontos pelos caminhos do jogo.
