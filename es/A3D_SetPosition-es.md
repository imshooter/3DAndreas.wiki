[English](A3D_SetPosition) | **Español** | [Português](A3D_SetPosition-pt-BR) | [Русский](A3D_SetPosition-ru)

Lleva un objeto con física a un lugar nuevo al instante.

Los objetos con física que descansan sobre él se despiertan y caen.

```pawn
native bool:A3D_SetPosition(Physic:physicid, Float:x, Float:y, Float:z);
```

## Parámetros

| Parámetro | Descripción |
| --- | --- |
| `Physic:physicid` | Objeto con física que se mueve. |
| `Float:x` | Posición en el eje X. |
| `Float:y` | Posición en el eje Y. |
| `Float:z` | Posición en el eje Z. |

## Devuelve

- `true` si se movió.
- `false` si `physicid` no es un objeto con física.

## Observaciones

El objeto salta al lugar nuevo y los jugadores lo ven allí al instante, sin movimiento intermedio. Su velocidad y su giro se conservan, así que una bola devuelta a su punto sigue rodando salvo que [A3D_SetVelocity](A3D_SetVelocity-es) la detenga.

Un objeto móvil se despierta. Un objeto estático o una zona se mueven sin despertar lo que tienen encima, así que muévelos solo donde no hay nada apoyado.

## Ejemplo

Devuelve una bola a su punto, quieta.

```pawn
stock ResetBall(Physic:ball, Float:x, Float:y, Float:z) {
    A3D_SetPosition(ball, x, y, z);
    A3D_SetVelocity(ball, 0.0, 0.0, 0.0);
}
```

## Relacionado

- [A3D_GetPosition](A3D_GetPosition-es): La posición de un objeto con física.
- [A3D_SetRotation](A3D_SetRotation-es): Gira un objeto con física a una rotación nueva al instante.
- [A3D_SetVelocity](A3D_SetVelocity-es): Fija la velocidad de un objeto con física móvil y lo despierta.
