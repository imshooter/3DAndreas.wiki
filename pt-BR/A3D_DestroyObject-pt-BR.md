[English](A3D_DestroyObject) | [Español](A3D_DestroyObject-es) | **Português** | [Русский](A3D_DestroyObject-ru)

Destrói um objeto com física, um objeto estático ou uma zona, e o objeto global que o mostra.

Objetos com física apoiados nele acordam e caem.

```pawn
native bool:A3D_DestroyObject(Physic:physicid);
```

## Parâmetros

| Parâmetro | Descrição |
| --- | --- |
| `Physic:physicid` | Objeto com física a destruir. |

## Retorno

- `true` quando ele foi destruído.
- `false` quando `physicid` não é um objeto com física.

## Observações

O objeto global que o componente criou é destruído junto com o corpo. Um objeto do streamer passado com a [A3D_AttachDynamicObject](A3D_AttachDynamicObject-pt-BR) não é, porque ele é do script.

Os ids são reaproveitados. Depois que um objeto é destruído, o próximo criado pode pegar o mesmo id, então coloque `INVALID_PHYSIC_ID` nas variáveis que guardavam ele. Destruir `INVALID_PHYSIC_ID` não faz nada.

Todo objeto que um script criou é destruído quando o script é descarregado. É seguro destruir um objeto dentro das próprias callbacks dele.

## Exemplo

Destrói cada objeto arremessado assim que ele para.

```pawn
public A3D_OnStopped(Physic:physicid, Float:x, Float:y, Float:z) {
    A3D_DestroyObject(physicid);

    return 1;
}
```

## Relacionadas

- [A3D_IsValidObject](A3D_IsValidObject-pt-BR): Se um objeto com física, um objeto estático ou uma zona existe.
- [A3D_CreateObject](A3D_CreateObject-pt-BR): Cria um objeto com física móvel com a forma da colisão de um modelo, ou como o `models.json` descreve o modelo.
- [A3D_OnStopped](A3D_OnStopped-pt-BR): Um objeto com física móvel parou, ou caiu abaixo de `3dandreas.floor` e foi parado ali.
