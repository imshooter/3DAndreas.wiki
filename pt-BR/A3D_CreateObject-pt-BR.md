[English](A3D_CreateObject) | [Español](A3D_CreateObject-es) | **Português** | [Русский](A3D_CreateObject-ru)

Cria um objeto com física móvel com a forma da colisão de um modelo, ou como o `models.json` descreve o modelo.

Um modelo do `models.json` pega a forma, o atrito, o quique, o amortecimento, o atrito de rolagem, a flutuação e o erro de sincronização que o arquivo dá, e a massa quando `mass` é `0.0`. O que o arquivo omite vem do modelo: a massa, do volume da forma e da densidade do material da maior parte da colisão; o atrito e o quique, desse mesmo material.

```pawn
native Physic:A3D_CreateObject(
    modelid,
    Float:x,
    Float:y,
    Float:z,
    Float:rx = 0.0,
    Float:ry = 0.0,
    Float:rz = 0.0,
    Float:mass = 0.0,
    worldid = -1,
    interiorid = -1
);
```

## Parâmetros

| Parâmetro | Descrição | Padrão |
| --- | --- | --- |
| `modelid` | Modelo mostrado, cuja colisão dá a forma. |  |
| `Float:x` | Posição no eixo X. |  |
| `Float:y` | Posição no eixo Y. |  |
| `Float:z` | Posição no eixo Z. |  |
| `Float:rx` | Rotação no eixo X. | `0.0` |
| `Float:ry` | Rotação no eixo Y. | `0.0` |
| `Float:rz` | Rotação no eixo Z. | `0.0` |
| `Float:mass` | Massa em quilos, ou `0.0` para a massa do `models.json` ou, sem ela, a que o modelo dá pelo volume. | `0.0` |
| `worldid` | Mundo virtual em que ele colide, ou `-1` para todos os mundos. | `-1` |
| `interiorid` | Interior a que ele pertence, ou `-1` para todos os interiores. | `-1` |

## Retorno

- O objeto com física.
- `INVALID_PHYSIC_ID` quando o modelo não tem colisão nem forma no `models.json`, ou o mundo está cheio.

## Observações

Um modelo listado no [models.json](Model-Settings-pt-BR) se move com a esfera, a caixa, o cilindro ou a colisão que o arquivo dá, e começa com o atrito, o quique, o amortecimento, o atrito de rolagem, a flutuação e o erro de sincronização dele. A massa é a do arquivo quando `mass` é `0.0`, o padrão, e uma massa passada pelo script vale mais.

Um modelo fora do arquivo, e cada massa, atrito e quique que uma entrada omite, são [estimados](Model-Settings-pt-BR) a partir do modelo: a massa, pelo volume da forma e pela densidade do material da colisão; o atrito e o quique, por esse material. Um caixote pesa alguns quilos e uma caçamba algumas centenas sem nenhuma linha no arquivo.

Um modelo a que o arquivo não dá forma se move com a envoltória convexa da colisão, ou com a única esfera ou caixa dela quando a colisão só tem uma. Um modelo oco, como uma lixeira ou um caixote aberto em cima, se move como um bloco maciço. Algo que nunca se move mantém a colisão exata com a [A3D_CreateStaticObject](A3D_CreateStaticObject-pt-BR).

Nesse caso, o modelo precisa ter colisão no [banco de dados do mapa](Map-Database-pt-BR). Ele tem todos os modelos do jogo e os que o SA-MP adiciona, mas alguns modelos não têm colisão, como bolas e armas, e os modelos que um servidor adiciona com `AddSimpleModel` não estão nele. Esses dão `INVALID_PHYSIC_ID`, a não ser que o [models.json](Model-Settings-pt-BR) dê uma forma a eles.

O componente cria um objeto global do mesmo modelo e move ele junto com o corpo. Um objeto global aparece em todos os mundos virtuais. Para mostrar o objeto num mundo só, crie o corpo com `-1` como modelo e passe um objeto do streamer para a [A3D_AttachDynamicObject](A3D_AttachDynamicObject-pt-BR).

Um objeto novo está acordado e cai na hora. A não ser que o [models.json](Model-Settings-pt-BR) ou o material do modelo digam outra coisa, ele começa com atrito `0.5`, quique `0.3`, amortecimento `0.1` e `0.3` e a gravidade normal. Objetos rápidos são varridos ao longo da trajetória a cada passo, então não atravessam paredes finas.

O objeto pertence ao script que o criou. A [A3D_OnCollided](A3D_OnCollided-pt-BR) e a [A3D_OnStopped](A3D_OnStopped-pt-BR) são chamadas nesse script, e o objeto é destruído quando esse script é descarregado.

## Exemplo

Solta um cone de trânsito com a física que o jogo dá para ele.

```pawn
public OnPlayerCommandText(playerid, cmdtext[]) {
    if (strcmp(cmdtext, "/cone", true) == 0) {
        new
            Float:x,
            Float:y,
            Float:z,
            Float:mass,
            Float:bounce,
            Float:buoyancy,
            Float:damping,
            Physic:cone
        ;

        GetPlayerPos(playerid, x, y, z);
        A3D_GetModelPhysics(1238, mass, bounce, buoyancy, damping);
        cone = A3D_CreateObject(
            1238,

            x,
            y + 2.0,
            z + 1.0,

            0.0,
            0.0,
            0.0,
            mass,
            GetPlayerVirtualWorld(playerid)
        );

        if (cone == INVALID_PHYSIC_ID) {
            return 1;
        }

        A3D_SetBounce(cone, bounce);
        A3D_SetDamping(cone, damping, 0.3);

        return 1;
    }

    return 0;
}
```

## Relacionadas

- [A3D_CreateSphere](A3D_CreateSphere-pt-BR): Cria um objeto com física móvel em forma de esfera.
- [A3D_CreateBox](A3D_CreateBox-pt-BR): Cria um objeto com física móvel em forma de caixa.
- [A3D_CreateStaticObject](A3D_CreateStaticObject-pt-BR): Cria um objeto com física que nunca se move, com a forma da colisão de um modelo.
- [A3D_GetModelPhysics](A3D_GetModelPhysics-pt-BR): Acha como o jogo move um modelo que pode ser derrubado, como uma lixeira ou um caixote, nos valores que as natives deste include recebem.
- [A3D_AttachDynamicObject](A3D_AttachDynamicObject-pt-BR): Mostra um objeto com física móvel com um objeto do streamer em vez de um objeto global.
- [A3D_DestroyObject](A3D_DestroyObject-pt-BR): Destrói um objeto com física, um objeto estático ou uma zona, e o objeto global que o mostra.
