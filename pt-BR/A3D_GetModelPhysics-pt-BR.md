[English](A3D_GetModelPhysics) | [Español](A3D_GetModelPhysics-es) | **Português** | [Русский](A3D_GetModelPhysics-ru)

Acha como o jogo move um modelo que pode ser derrubado, como uma lixeira ou um caixote, nos valores que as natives deste include recebem.

Os valores vêm do object.dat. A flutuação é `100.0` dividido pela parte do objeto que o jogo mantém embaixo da água, e o amortecimento corresponde à resistência do ar do jogo a 50 quadros por segundo.

```pawn
native bool:A3D_GetModelPhysics(
    modelid,
    &Float:mass,
    &Float:bounce,
    &Float:buoyancy,
    &Float:damping
);
```

## Parâmetros

| Parâmetro | Descrição |
| --- | --- |
| `modelid` | Modelo a ler. |
| `&Float:mass` | Massa em quilos, para a `A3D_CreateObject`. |
| `&Float:bounce` | Quique, para a `A3D_SetBounce`. |
| `&Float:buoyancy` | Flutuação, para a `A3D_SetBuoyancy`. |
| `&Float:damping` | Perda de velocidade, para o valor `linear` da `A3D_SetDamping`. |

## Retorno

- `true` quando os valores foram escritos.
- `false` quando o jogo nunca move o modelo ou o banco de dados não tem esses dados.

## Observações

Só os 826 modelos do `object.dat` têm esses dados: lixeiras, caixotes, cones, barris e outros objetos que o jogo deixa os jogadores derrubarem. Os valores são convertidos para o que as natives do include recebem:

| Valor | Do `object.dat` |
| --- | --- |
| `mass` | A massa, sem mudança. |
| `bounce` | A elasticidade, sem mudança. |
| `buoyancy` | `100.0` dividido pela parte do objeto que o jogo mantém embaixo da água. |
| `damping` | A resistência do ar, convertida em perda de velocidade por segundo nos 50 quadros por segundo do jogo. |

Alguns valores do jogo são estranhos. A bola de praia pesa 1.000 quilos e vários objetos que nunca deveriam se mexer pesam 99.999. Confira a massa antes de usar.

## Exemplo

Cria um objeto que se move como o jogo move.

```pawn
stock Physic:CreateGameObject(modelid, Float:x, Float:y, Float:z) {
    new
        Float:mass,
        Float:bounce,
        Float:buoyancy,
        Float:damping,
        Physic:physicid
    ;

    if (!A3D_GetModelPhysics(modelid, mass, bounce, buoyancy, damping)) {
        return A3D_CreateObject(modelid, x, y, z);
    }

    physicid = A3D_CreateObject(modelid, x, y, z, 0.0, 0.0, 0.0, mass);
    A3D_SetBounce(physicid, bounce);
    A3D_SetBuoyancy(physicid, buoyancy);
    A3D_SetDamping(physicid, damping, 0.3);

    return physicid;
}
```

## Relacionadas

- [A3D_CreateObject](A3D_CreateObject-pt-BR): Cria um objeto com física móvel com a forma da colisão de um modelo, ou como o `models.json` descreve o modelo.
- [A3D_SetBounce](A3D_SetBounce-pt-BR): Define o quanto um objeto com física quica.
- [A3D_SetBuoyancy](A3D_SetBuoyancy-pt-BR): Faz um objeto com física móvel boiar na água do mapa.
- [A3D_SetDamping](A3D_SetDamping-pt-BR): Define a rapidez com que um objeto com física móvel perde velocidade e giro sozinho.
