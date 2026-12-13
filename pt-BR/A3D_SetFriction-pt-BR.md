[English](A3D_SetFriction) | [Español](A3D_SetFriction-es) | **Português** | [Русский](A3D_SetFriction-ru)

Define o quanto um objeto com física agarra no que encosta.

```pawn
native bool:A3D_SetFriction(Physic:physicid, Float:friction);
```

## Parâmetros

| Parâmetro | Descrição |
| --- | --- |
| `Physic:physicid` | Objeto com física a mudar. |
| `Float:friction` | Atrito: `0.0` para gelo e cerca de `1.0` para borracha. Começa em `0.5`. |

## Retorno

- `true` quando o atrito foi definido.
- `false` quando `physicid` não é um objeto com física.

## Observações

O atrito de um contato é a raiz quadrada do produto dos atritos dos dois corpos. O mapa, os jogadores, os veículos e os atores têm `0.2`, então um objeto de `0.5` desliza no mapa com cerca de `0.32`. Um objeto de `0.0` desliza em tudo como no gelo.

Funciona em todo objeto com física, inclusive os estáticos, o que permite fazer pisos e rampas escorregadios.

## Exemplo

Uma rampa de gelo por onde os caixotes deslizam.

```pawn
public OnGameModeInit() {
    new const
        Physic:ramp = A3D_CreateStaticBox(4.0, 10.0, 0.3, 1700.0, -2470.0, 14.5, 20.0, 0.0, 0.0)
    ;

    A3D_SetFriction(ramp, 0.0);

    return 1;
}
```

## Relacionadas

- [A3D_SetBounce](A3D_SetBounce-pt-BR): Define o quanto um objeto com física quica.
- [A3D_SetRollingFriction](A3D_SetRollingFriction-pt-BR): Freia um objeto com física móvel numa quantidade constante, como uma bola rolando no pano.
- [A3D_SetDamping](A3D_SetDamping-pt-BR): Define a rapidez com que um objeto com física móvel perde velocidade e giro sozinho.
