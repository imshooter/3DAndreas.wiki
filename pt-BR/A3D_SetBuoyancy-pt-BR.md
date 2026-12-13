[English](A3D_SetBuoyancy) | [Español](A3D_SetBuoyancy-es) | **Português** | [Русский](A3D_SetBuoyancy-ru)

Faz um objeto com física móvel boiar na água do mapa.

Sem isso, os objetos afundam como pedras. Um objeto boia com `1.0 / buoyancy` do volume embaixo da superfície: `2.0` boia com metade dentro, `1.0` fica em qualquer profundidade, e menos que isso afunda devagar. Enquanto toca a água, ele perde `drag` da velocidade por segundo, então se acalma e para. A `A3D_GetModelPhysics` dá a flutuação que o jogo usa para um modelo.

```pawn
native bool:A3D_SetBuoyancy(Physic:physicid, Float:buoyancy, Float:drag = 1.0);
```

## Parâmetros

| Parâmetro | Descrição | Padrão |
| --- | --- | --- |
| `Physic:physicid` | Objeto com física a mudar. |  |
| `Float:buoyancy` | O quanto ele boia, ou `0.0` para parar de boiar. |  |
| `Float:drag` | Parte da velocidade que a água tira a cada segundo. | `1.0` |

## Retorno

- `true` quando a flutuação foi definida.
- `false` quando `physicid` não é um objeto com física móvel ou um valor é negativo.

## Observações

A água é a do [banco de dados do mapa](Map-Database-pt-BR). Com um banco de dados do ColAndreas não há água e nada boia.

O empuxo da água age na parte do objeto que está embaixo da superfície, então um objeto balança e se assenta na profundidade que a flutuação dá. Uma flutuação de `2.0` boia com metade do objeto dentro da água, e `4.0`, com um quarto. Enquanto o objeto toca a água, `drag` tira essa parte da velocidade dele a cada segundo, então ele se acalma e para.

A água de um interior colocado acima da cidade só empurra os objetos que estão nela, sem nada do mapa entre eles e a superfície.

## Exemplo

Joga no mar um caixote que boia como no jogo.

```pawn
stock Physic:ThrowCrate(Float:x, Float:y, Float:z) {
    new
        Float:mass,
        Float:bounce,
        Float:buoyancy,
        Float:damping,
        Physic:crate
    ;

    A3D_GetModelPhysics(1271, mass, bounce, buoyancy, damping);
    crate = A3D_CreateObject(1271, x, y, z, 0.0, 0.0, 0.0, mass);
    A3D_SetBuoyancy(crate, buoyancy);
    A3D_SetVelocity(crate, 0.0, 6.0, 3.0);

    return crate;
}
```

## Relacionadas

- [A3D_GetModelPhysics](A3D_GetModelPhysics-pt-BR): Acha como o jogo move um modelo que pode ser derrubado, como uma lixeira ou um caixote, nos valores que as natives deste include recebem.
- [A3D_GetWaterLevel](A3D_GetWaterLevel-pt-BR): Acha a altura da água num ponto do mapa.
- [A3D_IsPointInWater](A3D_IsPointInWater-pt-BR): Se um ponto está na água do mapa.
- [A3D_SetDamping](A3D_SetDamping-pt-BR): Define a rapidez com que um objeto com física móvel perde velocidade e giro sozinho.
