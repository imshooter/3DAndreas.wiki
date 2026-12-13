[English](A3D_GetObjectID) | [Español](A3D_GetObjectID-es) | **Português** | [Русский](A3D_GetObjectID-ru)

O objeto global que mostra um objeto com física.

```pawn
native A3D_GetObjectID(Physic:physicid);
```

## Parâmetros

| Parâmetro | Descrição |
| --- | --- |
| `Physic:physicid` | Objeto com física a ler. |

## Retorno

- O objeto.
- `INVALID_OBJECT_ID` quando ele não mostra nenhum ou `physicid` não é um objeto com física.

## Observações

Só um objeto móvel criado com um modelo tem objeto global. Objetos estáticos, zonas, objetos criados com o modelo `-1` e objetos passados para um objeto do streamer retornam `INVALID_OBJECT_ID`.

O componente move o objeto. Mudar o material, o texto ou a colisão com a câmera é seguro; mover não é, porque a próxima atualização coloca ele de volta.

## Exemplo

Impede a câmera de bater nas bolas.

```pawn
stock Physic:CreateBall(Float:x, Float:y, Float:z) {
    new const
        Physic:ball = A3D_CreateSphere(1598, 0.3, x, y, z, 0.5)
    ;

    SetObjectNoCameraCol(A3D_GetObjectID(ball));

    return ball;
}
```

## Relacionadas

- [A3D_AttachDynamicObject](A3D_AttachDynamicObject-pt-BR): Mostra um objeto com física móvel com um objeto do streamer em vez de um objeto global.
- [A3D_CreateObject](A3D_CreateObject-pt-BR): Cria um objeto com física móvel com a forma da colisão de um modelo, ou como o `models.json` descreve o modelo.
