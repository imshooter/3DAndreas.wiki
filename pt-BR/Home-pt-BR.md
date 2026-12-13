[English](Home) | [Español](Home-es) | **Português** | [Русский](Home-ru)

> [!NOTE]
> O 3DAndreas é experimental e já roda em produção. As natives ainda podem mudar de uma versão para outra. Ele foi feito com o Claude Opus 5.5, um modelo da [Anthropic](https://www.anthropic.com).

O 3DAndreas é um componente do open.mp que simula física no mapa de San Andreas com o [Jolt Physics](https://github.com/jrouwe/JoltPhysics), responde perguntas sobre esse mapa e acha rotas nele. Objetos com física caem, rolam, quicam e boiam, e os jogadores veem eles se mexerem. Os scripts perguntam o que um raio acerta, onde fica o chão, o que uma forma atravessa, onde tem água, o que um jogador tem na tela e qual o caminho para qualquer lugar, pela estrada ou a pé.

## Demonstração

[![Demonstração de física do 3DAndreas no open.mp](https://img.youtube.com/vi/Szcq4VUscAc/maxresdefault.jpg)](https://youtu.be/Szcq4VUscAc)

Objetos com física movidos pelo 3DAndreas, gravados no jogo num servidor open.mp. A imagem abre o vídeo no YouTube.

Esta wiki descreve a versão 0.9.0.

## Guias

- [Instalação](Installation-pt-BR): os arquivos de uma versão, o include e a primeira inicialização.
- [Configuração](Configuration-pt-BR): as configurações do `config.json` e quando mudar cada uma.
- [Objetos com física](Physics-Objects-pt-BR): objetos que se movem, objetos estáticos e zonas, o que os jogadores veem e como a simulação roda.
- [Configuração de modelos](Model-Settings-pt-BR): o `models.json`, a forma e os valores com que cada modelo começa.
- [Consultas ao mundo](World-Queries-pt-BR): o que raios, varreduras e sobreposições enxergam e o que respondem.
- [A tela](Screen-pt-BR): como a câmera de um jogador vira uma tela em unidades de text draw.
- [Rotas](Routes-pt-BR): as estradas e caminhos do jogo, como as rotas são encontradas e mostradas aos jogadores.
- [Malha de navegação](Navigation-Mesh-pt-BR): por onde um pedestre pode andar, como montar a malha e quanto ela custa.
- [Mesas de discos](Disc-Tables-pt-BR): tacadas de sinuca, discos de hóquei e pedras de curling calculados de uma vez e reproduzidos movendo objetos.
- [Banco de dados do mapa](Map-Database-pt-BR): o que o `world.db` guarda, como montá-lo e o formato dele.
- [Vindo do ColAndreas](Coming-from-ColAndreas-pt-BR): as diferenças e a native que substitui cada função.
- [Desempenho](Performance-pt-BR): quanto custa cada consulta e cada tipo de carga.

## Referência

- [Funções](Functions-pt-BR): cada native, o stock e as callbacks, por assunto.
- [Filtros de colisão](Collision-Flags-pt-BR), [Tipos de acerto](Hit-Types-pt-BR), [Superfícies](Surfaces-pt-BR), [Peças de veículos](Vehicle-Parts-pt-BR), [Tipos de rota](Route-Types-pt-BR) e [Curvas](Turns-pt-BR): as constantes do include.

## Um primeiro script

Solta um caixote na frente de um jogador e avisa quando ele chega no chão.

```pawn
#include <open.mp>
#include <3DAndreas>

public OnPlayerCommandText(playerid, cmdtext[]) {
    if (strcmp(cmdtext, "/crate", true) == 0) {
        new
            Float:x,
            Float:y,
            Float:z,
            Float:angle,
            Physic:crate
        ;

        GetPlayerPos(playerid, x, y, z);
        GetPlayerFacingAngle(playerid, angle);
        crate = A3D_CreateObject(
            1220,

            x - 2.0 * floatsin(angle, degrees),
            y + 2.0 * floatcos(angle, degrees),
            z + 2.0,

            0.0,
            0.0,
            angle,
            20.0,
            GetPlayerVirtualWorld(playerid)
        );
        A3D_SetExtra(crate, 0, playerid);

        return 1;
    }

    return 0;
}

public A3D_OnStopped(Physic:physicid, Float:x, Float:y, Float:z) {
    SendClientMessage(A3D_GetExtra(physicid, 0), -1, "Your crate landed.");

    return 1;
}
```

O [`examples/playground.pwn`](https://github.com/imshooter/3DAndreas/blob/main/examples/playground.pwn), no repositório, é um filterscript com um comando para cada tipo de recurso, e o [`examples/gps.pwn`](https://github.com/imshooter/3DAndreas/blob/main/examples/gps.pwn), um GPS que leva o jogador até o lugar que ele marca no mapa.
