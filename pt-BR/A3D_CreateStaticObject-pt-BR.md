[English](A3D_CreateStaticObject) | [Español](A3D_CreateStaticObject-es) | **Português** | [Русский](A3D_CreateStaticObject-ru)

Cria um objeto com física que nunca se move, com a forma da colisão de um modelo.

Nada é mostrado. Use embaixo de um objeto criado pelo script.

```pawn
native Physic:A3D_CreateStaticObject(
    modelid,
    Float:x,
    Float:y,
    Float:z,
    Float:rx = 0.0,
    Float:ry = 0.0,
    Float:rz = 0.0,
    worldid = -1,
    interiorid = -1
);
```

## Parâmetros

| Parâmetro | Descrição | Padrão |
| --- | --- | --- |
| `modelid` | Modelo cuja colisão dá a forma. |  |
| `Float:x` | Posição no eixo X. |  |
| `Float:y` | Posição no eixo Y. |  |
| `Float:z` | Posição no eixo Z. |  |
| `Float:rx` | Rotação no eixo X. | `0.0` |
| `Float:ry` | Rotação no eixo Y. | `0.0` |
| `Float:rz` | Rotação no eixo Z. | `0.0` |
| `worldid` | Mundo virtual em que ele colide, ou `-1` para todos os mundos. | `-1` |
| `interiorid` | Interior a que ele pertence, ou `-1` para todos os interiores. | `-1` |

## Retorno

- O objeto com física.
- `INVALID_PHYSIC_ID` quando o modelo não tem colisão ou o mundo está cheio.

## Observações

Um objeto estático mantém a colisão exata do modelo: as esferas, as caixas e as faces, cada uma com a própria superfície. Objetos com física quicam nele e as consultas acham ele como `A3D_HIT_STATIC`, com o id do objeto estático.

Nada é mostrado. Crie você mesmo o objeto que os jogadores veem, na mesma posição e rotação, com `CreateObject` ou `CreateDynamicObject`. O jogo também não sabe nada do objeto estático, então jogadores e veículos não colidem com ele, a não ser que o objeto que eles veem tenha colisão própria.

Use para todo objeto que um script mapeia e que objetos com física ou consultas precisam encontrar, como rampas, mesas, paredes e móveis. O mapa do jogo já está no componente e não precisa de nada.

## Exemplo

Mapeia uma rampa de manobras por onde as bolas sobem.

```pawn
public OnGameModeInit() {
    CreateObject(1634, 1700.0, -2470.0, 13.85, 0.0, 0.0, 0.0);
    A3D_CreateStaticObject(1634, 1700.0, -2470.0, 13.85, 0.0, 0.0, 0.0);

    return 1;
}
```

## Relacionadas

- [A3D_CreateObject](A3D_CreateObject-pt-BR): Cria um objeto com física móvel com a forma da colisão de um modelo, ou como o `models.json` descreve o modelo.
- [A3D_CreateStaticBox](A3D_CreateStaticBox-pt-BR): Cria uma caixa invisível que nunca se move, como uma parede ou um piso.
- [A3D_RemoveBuilding](A3D_RemoveBuilding-pt-BR): Remove os objetos do mapa de um modelo em volta de um ponto, como o `RemoveBuildingForPlayer` faz com o que os jogadores veem.
- [A3D_DestroyObject](A3D_DestroyObject-pt-BR): Destrói um objeto com física, um objeto estático ou uma zona, e o objeto global que o mostra.
