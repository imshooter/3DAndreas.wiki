[English](A3D_SetCollisions) | [Español](A3D_SetCollisions-es) | **Português** | [Русский](A3D_SetCollisions-ru)

Escolhe com o que um objeto com física móvel colide.

As zonas enxergam ele, seja qual for a escolha.

```pawn
native bool:A3D_SetCollisions(Physic:physicid, A3D_COLLIDE:flags);
```

## Parâmetros

| Parâmetro | Descrição |
| --- | --- |
| `Physic:physicid` | Objeto com física a mudar. |
| `A3D_COLLIDE:flags` | Com o que ele colide; `A3D_COLLIDE_ALL` por padrão. |

## Retorno

- `true` quando foi mudado.
- `false` quando `physicid` não é um objeto com física móvel.

## Observações

Dois corpos só colidem quando cada um colide com o que o outro é. Jogadores, veículos, atores, objetos estáticos e o mapa colidem com tudo, então só os flags do objeto móvel decidem. Dois objetos móveis colidem quando os dois têm `A3D_COLLIDE_OBJECTS`.

`A3D_COLLIDE_WATER` não faz efeito aqui. Os objetos nunca colidem com a água e boiam com a [A3D_SetBuoyancy](A3D_SetBuoyancy-pt-BR). As zonas enxergam um objeto sejam quais forem os flags dele. Veja [Filtros de colisão](Collision-Flags-pt-BR).

## Exemplo

Uma bola que atravessa jogadores e veículos, mas quica no mapa e em outras bolas.

```pawn
stock Physic:CreateGhostBall(Float:x, Float:y, Float:z) {
    new const
        Physic:ball = A3D_CreateSphere(1598, 0.3, x, y, z, 0.5)
    ;

    A3D_SetCollisions(ball, A3D_COLLIDE_MAP | A3D_COLLIDE_STATIC | A3D_COLLIDE_OBJECTS);

    return ball;
}
```

## Relacionadas

- [A3D_GetCollisions](A3D_GetCollisions-pt-BR): Com o que um objeto com física móvel colide.
- [A3D_SetCollisionSpeed](A3D_SetCollisionSpeed-pt-BR): Define o impacto mais lento de um objeto com física móvel que chama a `A3D_OnCollided`.
- [A3D_SetWorld](A3D_SetWorld-pt-BR): Leva um objeto com física, um objeto estático ou uma zona para outro mundo virtual.
