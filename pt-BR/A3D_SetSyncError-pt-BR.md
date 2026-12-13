[English](A3D_SetSyncError) | [Español](A3D_SetSyncError-es) | **Português** | [Русский](A3D_SetSyncError-ru)

Define o quanto o objeto que os jogadores veem pode se afastar do corpo antes de um novo movimento ser enviado.

Também limita a rotação: o objeto pode girar em relação ao corpo até o ângulo que move a ponta dele por essa distância. Objetos pequenos que precisam parecer exatos, como bolas de sinuca, precisam de um valor pequeno. Cada atualização enviada custa um pacote para cada jogador que vê o objeto.

```pawn
native bool:A3D_SetSyncError(Physic:physicid, Float:error);
```

## Parâmetros

| Parâmetro | Descrição |
| --- | --- |
| `Physic:physicid` | Objeto com física a mudar. |
| `Float:error` | Distância em metros. Começa em `3dandreas.sync_error`. |

## Retorno

- `true` quando a distância foi definida.
- `false` quando `physicid` não é um objeto com física móvel ou `error` não é positivo.

## Observações

O componente calcula onde os jogadores veem cada objeto a partir do último movimento que enviou. Um novo movimento é enviado quando esse lugar se afasta do corpo mais que essa distância, quando a rotação do objeto desloca a ponta dele mais que essa distância, ou quando o último movimento terminou e o corpo ainda se move. Um objeto que dorme desliza até onde parou em um décimo de segundo. O padrão, `3dandreas.sync_error`, é `0.1` metro, o que serve para objetos que o jogador não observa de perto. As bolas do [models.json](Model-Settings-pt-BR) usam `0.03`, e uma bola de sinuca precisa de cerca de `0.02`.

Cada atualização chega a cada jogador que vê o objeto, e um erro pequeno envia atualizações com mais frequência. A [A3D_GetStats](A3D_GetStats-pt-BR) conta elas. Veja [Objetos com física](Physics-Objects-pt-BR).

## Exemplo

```pawn
stock Physic:CreateCueBall(Float:x, Float:y, Float:z) {
    new const
        Physic:ball = A3D_CreateSphere(3003, 0.04, x, y, z, 0.17)
    ;

    A3D_SetSyncError(ball, 0.02);

    return ball;
}
```

## Relacionadas

- [A3D_GetStats](A3D_GetStats-pt-BR): O que o componente fez desde que o servidor iniciou.
- [A3D_AttachDynamicObject](A3D_AttachDynamicObject-pt-BR): Mostra um objeto com física móvel com um objeto do streamer em vez de um objeto global.
