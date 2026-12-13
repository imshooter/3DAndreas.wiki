[English](A3D_SetBounce) | [Español](A3D_SetBounce-es) | **Português** | [Русский](A3D_SetBounce-ru)

Define o quanto um objeto com física quica.

Dois objetos que se tocam quicam pelo produto dos quiques deles, e o mapa conta como `1.0`. Um objeto estático sem quique, como o pano de uma mesa, anula qualquer quique nele.

```pawn
native bool:A3D_SetBounce(Physic:physicid, Float:bounce);
```

## Parâmetros

| Parâmetro | Descrição |
| --- | --- |
| `Physic:physicid` | Objeto com física a mudar. |
| `Float:bounce` | Restituição: `0.0` sem quique e `1.0` para um quique perfeito. Começa em `0.3` para objetos móveis e em `1.0` para objetos estáticos e zonas. |

## Retorno

- `true` quando o quique foi definido.
- `false` quando `physicid` não é um objeto com física.

## Observações

O quique de um contato é o produto dos quiques dos dois corpos. O mapa, os jogadores, os veículos e os atores contam como `1.0` e não mudam o quique do objeto. Um objeto estático com quique `0.0` anula qualquer quique nele.

Impactos mais lentos que `3dandreas.bounce_speed`, `0.1` metro por segundo por padrão, nunca quicam, então objetos parados não ficam tremendo. Veja [Configuração](Configuration-pt-BR).

## Exemplo

Uma bola que quica bem em todo lugar, menos num colchonete macio.

```pawn
public OnGameModeInit() {
    new
        Physic:ball = A3D_CreateSphere(1598, 0.3, 1700.0, -2500.0, 20.0, 0.5),
        Physic:mat = A3D_CreateStaticBox(3.0, 3.0, 0.1, 1700.0, -2500.0, 12.6)
    ;

    A3D_SetBounce(ball, 0.9);
    A3D_SetBounce(mat, 0.0);

    return 1;
}
```

## Relacionadas

- [A3D_SetFriction](A3D_SetFriction-pt-BR): Define o quanto um objeto com física agarra no que encosta.
- [A3D_SetDamping](A3D_SetDamping-pt-BR): Define a rapidez com que um objeto com física móvel perde velocidade e giro sozinho.
- [A3D_GetModelPhysics](A3D_GetModelPhysics-pt-BR): Acha como o jogo move um modelo que pode ser derrubado, como uma lixeira ou um caixote, nos valores que as natives deste include recebem.
