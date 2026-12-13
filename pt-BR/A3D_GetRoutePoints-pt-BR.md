[English](A3D_GetRoutePoints) | [Español](A3D_GetRoutePoints-es) | **Português** | [Русский](A3D_GetRoutePoints-ru)

Copia pontos de uma rota para três arrays.

```pawn
native A3D_GetRoutePoints(
    Route:routeid,
    Float:x[],
    Float:y[],
    Float:z[],
    start = 0,
    size = sizeof (x)
);
```

## Parâmetros

| Parâmetro | Descrição | Padrão |
| --- | --- | --- |
| `Route:routeid` | Rota a ler. |  |
| `Float:x[]` | Pontos no eixo X. |  |
| `Float:y[]` | Pontos no eixo Y. |  |
| `Float:z[]` | Pontos no eixo Z. |  |
| `start` | Índice do primeiro ponto a copiar. | `0` |
| `size` | Espaço em cada array. | `sizeof (x)` |

## Retorno

- A quantidade de pontos copiados.

## Observações

Uma chamada copia quantos pontos couberem, o que é mais rápido que uma chamada para cada ponto de uma rota longa. `start` e `size` copiam uma rota em partes.

## Exemplo

Margeia uma rota com cones de trânsito.

```pawn
stock LineWithCones(Route:routeid) {
    new
        Float:x[256],
        Float:y[256],
        Float:z[256],
        count = A3D_GetRoutePoints(routeid, x, y, z)
    ;

    for (new index; index < count; index += 8) {
        CreateObject(1238, x[index], y[index], z[index], 0.0, 0.0, 0.0);
    }
}
```

## Relacionadas

- [A3D_GetRoutePoint](A3D_GetRoutePoint-pt-BR): Lê um ponto de uma rota.
- [A3D_GetRoutePointCount](A3D_GetRoutePointCount-pt-BR): Quantidade de pontos de uma rota, do início ao fim.
