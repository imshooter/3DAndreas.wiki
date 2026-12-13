[English](A3D_CreateExplosion) | [Español](A3D_CreateExplosion-es) | **Português** | [Русский](A3D_CreateExplosion-ru)

Empurra para longe de um ponto os objetos com física móveis em volta dele.

O empurrão vale `force` no centro e some aos poucos até `radius`. Objetos atrás de uma parede também são empurrados.

```pawn
native A3D_CreateExplosion(
    Float:x,
    Float:y,
    Float:z,
    Float:radius,
    Float:force,
    worldid = -1,
    interiorid = -1
);
```

## Parâmetros

| Parâmetro | Descrição | Padrão |
| --- | --- | --- |
| `Float:x` | Centro no eixo X. |  |
| `Float:y` | Centro no eixo Y. |  |
| `Float:z` | Centro no eixo Z. |  |
| `Float:radius` | Distância que a explosão alcança. |  |
| `Float:force` | Impulso no centro, em quilos vezes metros por segundo. |  |
| `worldid` | Mundo virtual da explosão, ou `-1` para todos os mundos. | `-1` |
| `interiorid` | Interior a que ela pertence, ou `-1` para todos os interiores. | `-1` |

## Retorno

- A quantidade de objetos empurrados.

## Observações

Só os objetos com física móveis são empurrados, ao longo da linha do centro até o centro de massa deles. O empurrão vale `force` no centro e diminui por igual até sumir em `radius`. Como qualquer impulso, ele move mais um objeto leve que um pesado. Paredes não protegem nada.

Ela não mostra nada e não machuca ninguém. Chame a `CreateExplosion` para a explosão que os jogadores veem e sentem.

## Exemplo

Uma granada que também arremessa os objetos em volta dela.

```pawn
stock Blast(Float:x, Float:y, Float:z, worldid) {
    CreateExplosion(x, y, z, 12, 6.0);
    A3D_CreateExplosion(x, y, z, 8.0, 300.0, worldid);
}
```

## Relacionadas

- [A3D_ApplyImpulse](A3D_ApplyImpulse-pt-BR): Empurra um objeto com física móvel pelo centro de massa.
- [A3D_OverlapSphere](A3D_OverlapSphere-pt-BR): Acha tudo o que uma esfera sobrepõe.
