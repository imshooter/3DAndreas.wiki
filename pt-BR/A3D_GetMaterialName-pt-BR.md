[English](A3D_GetMaterialName) | [Español](A3D_GetMaterialName-es) | **Português** | [Русский](A3D_GetMaterialName-ru)

Acha o nome que o jogo dá a uma superfície, como `TARMAC` ou `GRASS_SHORT_LUSH`.

```pawn
native bool:A3D_GetMaterialName(material, name[], size = sizeof (name));
```

## Parâmetros

| Parâmetro | Descrição | Padrão |
| --- | --- | --- |
| `material` | Superfície, como as natives que acertam algo dão. |  |
| `name[]` | O nome. |  |
| `size` | Espaço em `name`. | `sizeof (name)` |

## Retorno

- `true` quando o nome foi escrito.
- `false` quando essa superfície não existe ou o banco de dados não tem superfícies.

## Observações

Os nomes são os do `surfinfo.dat`, como `TARMAC`, `GRASS_SHORT_LUSH` ou `WOOD_SOLID`. [Superfícies](Surfaces-pt-BR) lista as 179. Jogadores têm `PED` e veículos `CAR`.

Um banco de dados do ColAndreas não tem superfícies, e a native retorna `false`.

## Exemplo

Diz para um jogador em que ele está pisando.

```pawn
stock TellGround(playerid) {
    new
        Float:x,
        Float:y,
        Float:z,
        Float:hitX,
        Float:hitY,
        Float:hitZ,
        A3D_HIT:type,
        hitid,
        material,
        name[32]
    ;

    GetPlayerPos(playerid, x, y, z);

    if (!A3D_RayCast(
        x,
        y,
        z,

        x,
        y,
        z - 3.0,

        hitX,
        hitY,
        hitZ,

        type,
        hitid,
        material,

        .flags = A3D_COLLIDE_MAP
    )) {
        return;
    }

    if (!A3D_GetMaterialName(material, name)) {
        return;
    }

    SendClientMessage(playerid, -1, "You stand on %s.", name);
}
```

## Relacionadas

- [A3D_GetMaterialFlags](A3D_GetMaterialFlags-pt-BR): Acha o que o jogo diz de uma superfície, como se as balas atravessam ela ou se ela é areia, vidro ou escada.
- [A3D_RayCast](A3D_RayCast-pt-BR): Acha a primeira coisa que um segmento entre dois pontos acerta.
