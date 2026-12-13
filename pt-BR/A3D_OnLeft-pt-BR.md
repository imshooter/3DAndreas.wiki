[English](A3D_OnLeft) | [Español](A3D_OnLeft-es) | **Português** | [Русский](A3D_OnLeft-ru)

Um objeto com física móvel saiu de uma zona.

```pawn
public A3D_OnLeft(Physic:zoneid, Physic:physicid)
```

## Parâmetros

| Parâmetro | Descrição |
| --- | --- |
| `Physic:zoneid` | Zona de onde ele saiu. |
| `Physic:physicid` | Objeto com física que saiu. |

## Observações

A callback vem quando um objeto que estava dentro de uma zona deixa de se sobrepor a ela, no script que criou a zona. Um objeto destruído dentro de uma zona, ou uma zona destruída em volta de um objeto, não chama nada.

## Exemplo

Termina uma rodada quando a bola sai do campo.

```pawn
static
    Physic:gPitch
;

public OnGameModeInit() {
    gPitch = A3D_CreateZone(40.0, 25.0, 6.0, 1700.0, -2500.0, 15.5);

    return 1;
}

public A3D_OnLeft(Physic:zoneid, Physic:physicid) {
    if (zoneid != gPitch) {
        return 1;
    }

    SendClientMessageToAll(-1, "The ball is out.");
    A3D_SetPosition(physicid, 1700.0, -2500.0, 14.0);
    A3D_SetVelocity(physicid, 0.0, 0.0, 0.0);

    return 1;
}
```

## Relacionadas

- [A3D_OnEntered](A3D_OnEntered-pt-BR): Um objeto com física móvel entrou numa zona.
- [A3D_CreateZone](A3D_CreateZone-pt-BR): Cria uma zona em forma de caixa que avisa quando objetos com física móveis entram e saem dela.
- [A3D_CreateZoneSphere](A3D_CreateZoneSphere-pt-BR): Cria uma zona em forma de esfera que avisa quando objetos com física móveis entram e saem dela.
