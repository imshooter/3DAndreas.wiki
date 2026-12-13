[English](A3D_OnEntered) | [Español](A3D_OnEntered-es) | **Português** | [Русский](A3D_OnEntered-ru)

Um objeto com física móvel entrou numa zona.

```pawn
public A3D_OnEntered(Physic:zoneid, Physic:physicid)
```

## Parâmetros

| Parâmetro | Descrição |
| --- | --- |
| `Physic:zoneid` | Zona em que ele entrou. |
| `Physic:physicid` | Objeto com física que entrou. |

## Observações

Só objetos com física móveis entram em zonas, no mundo virtual da zona. A callback é chamada no script que criou a zona, depois do passo em que o objeto começou a se sobrepor a ela. Um objeto que para dentro de uma zona continua dentro, e acordar lá dentro não chama nada. Uma zona criada ou movida em cima de um objeto chama a callback no passo seguinte.

## Exemplo

```pawn
static
    Physic:gBasket
;

public OnGameModeInit() {
    gBasket = A3D_CreateZoneSphere(0.2, 1700.0, -2500.0, 15.6);

    return 1;
}

public A3D_OnEntered(Physic:zoneid, Physic:physicid) {
    if (zoneid == gBasket) {
        SendClientMessageToAll(-1, "Two points!");
    }

    return 1;
}
```

## Relacionadas

- [A3D_OnLeft](A3D_OnLeft-pt-BR): Um objeto com física móvel saiu de uma zona.
- [A3D_CreateZone](A3D_CreateZone-pt-BR): Cria uma zona em forma de caixa que avisa quando objetos com física móveis entram e saem dela.
- [A3D_CreateZoneSphere](A3D_CreateZoneSphere-pt-BR): Cria uma zona em forma de esfera que avisa quando objetos com física móveis entram e saem dela.
