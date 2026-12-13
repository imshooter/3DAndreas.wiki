[English](A3D_OnCollided) | [Español](A3D_OnCollided-es) | **Português** | [Русский](A3D_OnCollided-ru)

Um objeto com física móvel bateu em algo mais rápido que a velocidade de colisão dele.

```pawn
public A3D_OnCollided(Physic:physicid, A3D_HIT:type, hitid, Float:x, Float:y, Float:z, Float:speed)
```

## Parâmetros

| Parâmetro | Descrição |
| --- | --- |
| `Physic:physicid` | Objeto com física que bateu. |
| `A3D_HIT:type` | No que ele bateu. |
| `hitid` | Modelo do objeto do mapa, ou o objeto com física, objeto estático, jogador, veículo ou ator em que ele bateu. |
| `Float:x` | Ponto de contato no eixo X. |
| `Float:y` | Ponto de contato no eixo Y. |
| `Float:z` | Ponto de contato no eixo Z. |
| `Float:speed` | Velocidade do impacto, em metros por segundo. |

## Observações

A callback vem uma vez quando um contato começa, nunca enquanto ele dura. Ela é chamada no script que criou o objeto, depois do passo que viu o impacto, e o valor de retorno não é usado.

- `speed` é a velocidade com que os dois corpos se encontraram, ao longo da linha do contato. Contatos mais lentos que a velocidade de colisão do objeto, `3dandreas.collision_speed` por padrão, não chamam nada. Veja [A3D_SetCollisionSpeed](A3D_SetCollisionSpeed-pt-BR).
- Quando dois objetos móveis se batem, cada um recebe a própria chamada, no script que o criou, com o outro como `hitid`.
- Só objetos móveis recebem chamadas. O mapa, os objetos estáticos, os jogadores, os veículos e os atores são aquilo em que eles batem.
- Um objeto que dorme perde os contatos, então aquilo em que ele está apoiado conta como contato novo quando ele acorda. Uma velocidade de colisão maior que zero deixa esses contatos de fora.

É seguro destruir o objeto dentro da callback.

## Exemplo

Machuca um jogador de acordo com a velocidade do que bate nele.

```pawn
public A3D_OnCollided(Physic:physicid, A3D_HIT:type, hitid, Float:x, Float:y, Float:z, Float:speed) {
    if (type != A3D_HIT_PLAYER) {
        return 1;
    }

    new
        Float:health
    ;

    GetPlayerHealth(hitid, health);
    SetPlayerHealth(hitid, health - speed * 2.0);

    return 1;
}
```

## Relacionadas

- [A3D_SetCollisionSpeed](A3D_SetCollisionSpeed-pt-BR): Define o impacto mais lento de um objeto com física móvel que chama a `A3D_OnCollided`.
- [A3D_OnStopped](A3D_OnStopped-pt-BR): Um objeto com física móvel parou, ou caiu abaixo de `3dandreas.floor` e foi parado ali.
- [A3D_SetExtra](A3D_SetExtra-pt-BR): Guarda um número num objeto com física, como o item que ele representa.
