[English](A3D_PredictTrajectory) | [Español](A3D_PredictTrajectory-es) | **Português** | [Русский](A3D_PredictTrajectory-ru)

Acompanha algo arremessado, como uma granada, e acha onde ele cai primeiro.

A trajetória é a curva do arremesso sob `gravity`, sem resistência do ar. Com um `radius`, é seguida uma esfera desse tamanho, e o ponto é o centro dela quando encosta em algo. Comece fora de quem arremessa, ou deixe `A3D_COLLIDE_PLAYERS` de fora de `flags`.

```pawn
native bool:A3D_PredictTrajectory(
    Float:x,
    Float:y,
    Float:z,
    Float:vx,
    Float:vy,
    Float:vz,
    &Float:hitX,
    &Float:hitY,
    &Float:hitZ,
    &Float:time = 0.0,
    &A3D_HIT:type = A3D_HIT_MAP,
    &hitid = 0,
    &material = 0,
    Float:radius = 0.0,
    Float:gravity = 9.81,
    Float:duration = 10.0,
    worldid = -1,
    A3D_COLLIDE:flags = A3D_COLLIDE_ALL,
    interiorid = -1
);
```

## Parâmetros

| Parâmetro | Descrição | Padrão |
| --- | --- | --- |
| `Float:x` | Início no eixo X. |  |
| `Float:y` | Início no eixo Y. |  |
| `Float:z` | Início no eixo Z. |  |
| `Float:vx` | Velocidade no eixo X, em metros por segundo. |  |
| `Float:vy` | Velocidade no eixo Y. |  |
| `Float:vz` | Velocidade no eixo Z. |  |
| `&Float:hitX` | Ponto onde ele cai, no eixo X. |  |
| `&Float:hitY` | Ponto no eixo Y. |  |
| `&Float:hitZ` | Ponto no eixo Z. |  |
| `&Float:time` | Segundos que ele voa. | `0.0` |
| `&A3D_HIT:type` | Onde ele cai. | `A3D_HIT_MAP` |
| `&hitid` | Modelo do objeto do mapa, ou o objeto com física, objeto estático, jogador, veículo ou ator. | `0` |
| `&material` | Superfície do jogo onde ele cai. | `0` |
| `Float:radius` | Raio do que é arremessado, ou `0.0` para um ponto. | `0.0` |
| `Float:gravity` | Gravidade em metros por segundo ao quadrado. | `9.81` |
| `Float:duration` | Voo mais longo acompanhado, em segundos. | `10.0` |
| `worldid` | Mundo virtual onde procurar, ou `-1` para todos os mundos. | `-1` |
| `A3D_COLLIDE:flags` | Onde ele pode cair. | `A3D_COLLIDE_ALL` |
| `interiorid` | Interior a que se aplica, ou `-1` para todos os interiores. | `-1` |

## Retorno

- `true` quando ele cai dentro de `duration`.
- `false` quando continua voando ou cai abaixo de `3dandreas.floor`.

## Como funciona

O voo é cortado em passos de 1/30 de segundo. Cada passo segue a linha reta entre dois pontos da curva, como um raio ou, com um `radius`, como uma varredura de esfera. Um passo se afasta da curva menos de dois milímetros na gravidade do jogo, então o ponto de queda fica na curva. `time` é medido ao longo do passo em que ele cai.

O arremesso não tem resistência do ar nem quique. O primeiro toque é a queda. A busca termina em `duration`, ou quando a trajetória desce abaixo de `3dandreas.floor`.

Um arremesso que cai a 60 metros custa cerca de 60 microssegundos.

## Notas

- Comece o arremesso fora de quem arremessa, ou deixe `A3D_COLLIDE_PLAYERS` de fora dos flags; senão, ele cai em quem arremessou na hora.
- Com `A3D_COLLIDE_WATER` nos flags, o arremesso cai na água. Sem ele, cai no fundo.
- O resultado bate com um objeto com física arremessado do mesmo jeito só até ele encostar em algo pela primeira vez, porque depois o objeto quica e rola.

## Exemplo

Marca onde cairia uma granada arremessada para onde a câmera olha.

```pawn
stock MarkGrenade(playerid) {
    new
        Float:x,
        Float:y,
        Float:z,
        Float:frontX,
        Float:frontY,
        Float:frontZ,
        Float:hitX,
        Float:hitY,
        Float:hitZ,
        Float:time,
        A3D_HIT:type,
        hitid,
        material
    ;

    GetPlayerPos(playerid, x, y, z);
    GetPlayerCameraFrontVector(playerid, frontX, frontY, frontZ);

    if (!A3D_PredictTrajectory(
        x,
        y,
        z + 0.7,

        frontX * 15.0,
        frontY * 15.0,
        frontZ * 15.0 + 4.0,

        hitX,
        hitY,
        hitZ,

        time,
        type,
        hitid,
        material,
        0.1,

        .worldid = GetPlayerVirtualWorld(playerid),
        .flags = A3D_COLLIDE_ALL & ~A3D_COLLIDE_PLAYERS
    )) {
        return;
    }

    SetPlayerCheckpoint(playerid, hitX, hitY, hitZ, 1.0);
}
```

## Relacionadas

- [A3D_SweepSphere](A3D_SweepSphere-pt-BR): Move uma esfera ao longo de um segmento e acha onde ela encosta em algo primeiro.
- [A3D_RayCast](A3D_RayCast-pt-BR): Acha a primeira coisa que um segmento entre dois pontos acerta.
- [A3D_SetGravity](A3D_SetGravity-pt-BR): Define com que força um objeto com física móvel cai.
