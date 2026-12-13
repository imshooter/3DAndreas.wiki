[English](A3D_SetDamping) | [Español](A3D_SetDamping-es) | **Português** | [Русский](A3D_SetDamping-ru)

Define a rapidez com que um objeto com física móvel perde velocidade e giro sozinho.

```pawn
native bool:A3D_SetDamping(Physic:physicid, Float:linear, Float:angular);
```

## Parâmetros

| Parâmetro | Descrição |
| --- | --- |
| `Physic:physicid` | Objeto com física a mudar. |
| `Float:linear` | Perda de velocidade. Começa em `0.1`. |
| `Float:angular` | Perda de giro. Começa em `0.3`. |

## Retorno

- `true` quando o amortecimento foi definido.
- `false` quando `physicid` não é um objeto com física móvel.

## Observações

O amortecimento tira uma parte da velocidade a cada segundo, como a resistência do ar. Com um amortecimento linear de `0.1`, um objeto perde cerca de um décimo da velocidade por segundo. A velocidade perdida cresce com a velocidade, então o amortecimento freia muito mais os objetos rápidos que os lentos. Para objetos que precisam parar num ritmo constante no chão, use a [A3D_SetRollingFriction](A3D_SetRollingFriction-pt-BR).

A [A3D_GetModelPhysics](A3D_GetModelPhysics-pt-BR) dá o amortecimento linear que o jogo usa para um modelo.

## Exemplo

Uma pena que desce flutuando devagar.

```pawn
stock Physic:DropFeather(Float:x, Float:y, Float:z) {
    new const
        Physic:feather = A3D_CreateSphere(-1, 0.05, x, y, z, 0.01)
    ;

    A3D_SetDamping(feather, 3.0, 3.0);

    return feather;
}
```

## Relacionadas

- [A3D_SetRollingFriction](A3D_SetRollingFriction-pt-BR): Freia um objeto com física móvel numa quantidade constante, como uma bola rolando no pano.
- [A3D_SetBuoyancy](A3D_SetBuoyancy-pt-BR): Faz um objeto com física móvel boiar na água do mapa.
- [A3D_GetModelPhysics](A3D_GetModelPhysics-pt-BR): Acha como o jogo move um modelo que pode ser derrubado, como uma lixeira ou um caixote, nos valores que as natives deste include recebem.
