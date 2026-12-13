[English](A3D_CreateZone) | [Español](A3D_CreateZone-es) | **Português** | [Русский](A3D_CreateZone-ru)

Cria uma zona em forma de caixa que avisa quando objetos com física móveis entram e saem dela.

Uma zona não barra nada. A `A3D_OnEntered` e a `A3D_OnLeft` são chamadas no script que a criou. Um objeto que para dentro da zona continua dentro até sair.

```pawn
native Physic:A3D_CreateZone(
    Float:sizeX,
    Float:sizeY,
    Float:sizeZ,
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
| `Float:sizeX` | Tamanho no eixo X. |  |
| `Float:sizeY` | Tamanho no eixo Y. |  |
| `Float:sizeZ` | Tamanho no eixo Z. |  |
| `Float:x` | Posição no eixo X. |  |
| `Float:y` | Posição no eixo Y. |  |
| `Float:z` | Posição no eixo Z. |  |
| `Float:rx` | Rotação no eixo X. | `0.0` |
| `Float:ry` | Rotação no eixo Y. | `0.0` |
| `Float:rz` | Rotação no eixo Z. | `0.0` |
| `worldid` | Mundo virtual que ela vigia, ou `-1` para todos os mundos. | `-1` |
| `interiorid` | Interior a que ela pertence, ou `-1` para todos os interiores. | `-1` |

## Retorno

- A zona.
- `INVALID_PHYSIC_ID` quando um tamanho não é positivo ou o mundo está cheio.

## Observações

Uma zona não barra nada e nenhuma consulta acha ela. Ela só avisa sobre objetos com física móveis. Jogadores, veículos, atores e objetos estáticos nunca entram nela.

A [A3D_OnEntered](A3D_OnEntered-pt-BR) é chamada quando um objeto começa a se sobrepor à zona, e a [A3D_OnLeft](A3D_OnLeft-pt-BR), quando deixa de se sobrepor. Um objeto que para dentro de uma zona continua dentro, e o próximo movimento dele não chama nada até ele sair. Uma zona criada em cima de um objeto que já está dentro chama a [A3D_OnEntered](A3D_OnEntered-pt-BR) no próximo passo. As chamadas vêm depois do passo que viu a mudança, no script que criou a zona. Os filtros de colisão do objeto não importam: uma zona enxerga todos os objetos móveis do mundo dela.

Use zonas para gols, caçapas, cestas e as bordas de uma área de jogo.

## Exemplo

Conta os gols de um jogo de bola.

```pawn
static
    Physic:gGoal,
    gGoals
;

public OnGameModeInit() {
    gGoal = A3D_CreateZone(1.0, 7.3, 2.4, 1750.0, -2500.0, 13.75);

    return 1;
}

public A3D_OnEntered(Physic:zoneid, Physic:physicid) {
    if (zoneid != gGoal) {
        return 1;
    }

    SendClientMessageToAll(-1, "Goal number %i!", ++gGoals);

    return 1;
}
```

## Relacionadas

- [A3D_CreateZoneSphere](A3D_CreateZoneSphere-pt-BR): Cria uma zona em forma de esfera que avisa quando objetos com física móveis entram e saem dela.
- [A3D_OnEntered](A3D_OnEntered-pt-BR): Um objeto com física móvel entrou numa zona.
- [A3D_OnLeft](A3D_OnLeft-pt-BR): Um objeto com física móvel saiu de uma zona.
- [A3D_DestroyObject](A3D_DestroyObject-pt-BR): Destrói um objeto com física, um objeto estático ou uma zona, e o objeto global que o mostra.
