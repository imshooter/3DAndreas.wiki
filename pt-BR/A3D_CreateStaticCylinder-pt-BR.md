[English](A3D_CreateStaticCylinder) | [Español](A3D_CreateStaticCylinder-es) | **Português** | [Русский](A3D_CreateStaticCylinder-ru)

Cria um cilindro em pé invisível que nunca se move, como uma coluna.

```pawn
native Physic:A3D_CreateStaticCylinder(
    Float:radius,
    Float:height,
    Float:x,
    Float:y,
    Float:z,
    Float:rx = 0.0,
    Float:ry = 0.0,
    Float:rz = 0.0,
    worldid = -1,
    interiorid = -1
);
```

## Parâmetros

| Parâmetro | Descrição | Padrão |
| --- | --- | --- |
| `Float:radius` | Raio do cilindro. |  |
| `Float:height` | Altura do cilindro. |  |
| `Float:x` | Posição do centro no eixo X. |  |
| `Float:y` | Posição do centro no eixo Y. |  |
| `Float:z` | Posição do centro no eixo Z. |  |
| `Float:rx` | Rotação no eixo X. | `0.0` |
| `Float:ry` | Rotação no eixo Y. | `0.0` |
| `Float:rz` | Rotação no eixo Z. | `0.0` |
| `worldid` | Mundo virtual em que ele colide, ou `-1` para todos os mundos. | `-1` |
| `interiorid` | Interior a que ele pertence, ou `-1` para todos os interiores. | `-1` |

## Retorno

- O objeto com física.
- `INVALID_PHYSIC_ID` quando o raio ou a altura não são positivos, ou o mundo está cheio.

## Observações

Antes da rotação, o cilindro fica em pé ao longo do eixo Z, com a posição no meio da altura. Uma rotação de `90.0` no eixo X ou Y deita ele.

Uma coluna redonda desvia as bolas pelo ângulo em que elas batem, enquanto uma caixa devolveria elas em linha reta.

## Exemplo

Coloca o poste de uma cesta de basquete.

```pawn
public OnGameModeInit() {
    A3D_CreateStaticCylinder(0.1, 3.0, 1700.0, -2500.0, 14.0);

    return 1;
}
```

## Relacionadas

- [A3D_CreateStaticBox](A3D_CreateStaticBox-pt-BR): Cria uma caixa invisível que nunca se move, como uma parede ou um piso.
- [A3D_CreateStaticObject](A3D_CreateStaticObject-pt-BR): Cria um objeto com física que nunca se move, com a forma da colisão de um modelo.
