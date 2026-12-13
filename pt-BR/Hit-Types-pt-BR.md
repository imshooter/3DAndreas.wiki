[English](Hit-Types) | [Español](Hit-Types-es) | **Português** | [Русский](Hit-Types-ru)

Toda native que encontra algo dá o tipo num `A3D_HIT` e o id em `hitid`. A callback [A3D_OnCollided](A3D_OnCollided-pt-BR) dá os dois para o que um objeto móvel acertou.

| Tipo | Valor | `hitid` | `material` |
| --- | --- | --- | --- |
| `A3D_HIT_MAP` | `0` | O modelo do objeto do mapa | A superfície da parte acertada |
| `A3D_HIT_OBJECT` | `1` | O objeto com física | `0` para esferas e caixas, a superfície do modelo para objetos com forma de modelo |
| `A3D_HIT_STATIC` | `2` | O objeto estático | A superfície da parte acertada, `0` para caixas e cilindros |
| `A3D_HIT_PLAYER` | `3` | O jogador | `62`, a superfície `PED` |
| `A3D_HIT_VEHICLE` | `4` | O veículo | `63`, a superfície `CAR` |
| `A3D_HIT_WATER` | `5` | `0` | `0` |
| `A3D_HIT_ACTOR` | `6` | O ator | `62`, a superfície `PED` |

O id de um objeto com física ou de um objeto estático precisa ganhar a tag de volta antes de ser usado:

```pawn
public A3D_OnCollided(Physic:physicid, A3D_HIT:type, hitid, Float:x, Float:y, Float:z, Float:speed) {
    if (type == A3D_HIT_OBJECT) {
        A3D_SetVelocity(Physic:hitid, 0.0, 0.0, 0.0);
    }

    return 1;
}
```

Um objeto móvel com forma de modelo se move com uma superfície só, a da primeira parte da colisão. Um objeto estático mantém a superfície de cada parte. Veja [Superfícies](Surfaces-pt-BR).
