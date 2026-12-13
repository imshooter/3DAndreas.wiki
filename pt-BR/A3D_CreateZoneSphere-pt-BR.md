[English](A3D_CreateZoneSphere) | [Español](A3D_CreateZoneSphere-es) | **Português** | [Русский](A3D_CreateZoneSphere-ru)

Cria uma zona em forma de esfera que avisa quando objetos com física móveis entram e saem dela.

```pawn
native Physic:A3D_CreateZoneSphere(
    Float:radius,
    Float:x,
    Float:y,
    Float:z,
    worldid = -1,
    interiorid = -1
);
```

## Parâmetros

| Parâmetro | Descrição | Padrão |
| --- | --- | --- |
| `Float:radius` | Raio da esfera. |  |
| `Float:x` | Posição no eixo X. |  |
| `Float:y` | Posição no eixo Y. |  |
| `Float:z` | Posição no eixo Z. |  |
| `worldid` | Mundo virtual que ela vigia, ou `-1` para todos os mundos. | `-1` |
| `interiorid` | Interior a que ela pertence, ou `-1` para todos os interiores. | `-1` |

## Retorno

- A zona.
- `INVALID_PHYSIC_ID` quando o raio não é positivo ou o mundo está cheio.

## Observações

Igual à [A3D_CreateZone](A3D_CreateZone-pt-BR), com forma de esfera, que serve para buracos e caçapas.

## Exemplo

Tira uma bola da mesa quando ela cai numa caçapa.

```pawn
static
    Physic:gPocket
;

public OnGameModeInit() {
    gPocket = A3D_CreateZoneSphere(0.08, 1701.1, -2499.4, 13.4);

    return 1;
}

public A3D_OnEntered(Physic:zoneid, Physic:physicid) {
    if (zoneid != gPocket) {
        return 1;
    }

    A3D_DestroyObject(physicid);

    return 1;
}
```

## Relacionadas

- [A3D_CreateZone](A3D_CreateZone-pt-BR): Cria uma zona em forma de caixa que avisa quando objetos com física móveis entram e saem dela.
- [A3D_OnEntered](A3D_OnEntered-pt-BR): Um objeto com física móvel entrou numa zona.
- [A3D_OnLeft](A3D_OnLeft-pt-BR): Um objeto com física móvel saiu de uma zona.
