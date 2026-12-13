[English](A3D_ApplyImpulse) | [Español](A3D_ApplyImpulse-es) | **Português** | [Русский](A3D_ApplyImpulse-ru)

Empurra um objeto com física móvel pelo centro de massa.

```pawn
native bool:A3D_ApplyImpulse(Physic:physicid, Float:x, Float:y, Float:z);
```

## Parâmetros

| Parâmetro | Descrição |
| --- | --- |
| `Physic:physicid` | Objeto com física a empurrar. |
| `Float:x` | Impulso no eixo X, em quilos vezes metros por segundo. |
| `Float:y` | Impulso no eixo Y. |
| `Float:z` | Impulso no eixo Z. |

## Retorno

- `true` quando o impulso foi aplicado.
- `false` quando `physicid` não é um objeto com física móvel.

## Observações

Um impulso muda a velocidade pelo impulso dividido pela massa, então o mesmo empurrão joga longe uma bola leve e quase não mexe um caixote pesado. Um impulso de `10.0` dá 20 metros por segundo a uma bola de meio quilo e meio metro por segundo a um caixote de 20 quilos.

O empurrão passa pelo centro de massa, então não adiciona giro. Ele acorda o objeto.

## Exemplo

Um soco que empurra o objeto que ele acerta.

```pawn
stock Punch(playerid, Physic:physicid) {
    new
        Float:angle
    ;

    GetPlayerFacingAngle(playerid, angle);
    A3D_ApplyImpulse(
        physicid,
        -floatsin(angle, degrees) * 40.0,
        floatcos(angle, degrees) * 40.0,
        10.0
    );
}
```

## Relacionadas

- [A3D_SetVelocity](A3D_SetVelocity-pt-BR): Define a velocidade de um objeto com física móvel e acorda ele.
- [A3D_SetAcceleration](A3D_SetAcceleration-pt-BR): Empurra um objeto com física móvel com uma aceleração constante até ela ser zerada.
- [A3D_CreateExplosion](A3D_CreateExplosion-pt-BR): Empurra para longe de um ponto os objetos com física móveis em volta dele.
