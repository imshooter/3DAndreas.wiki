[English](A3D_CreateStaticBox) | [Español](A3D_CreateStaticBox-es) | **Português** | [Русский](A3D_CreateStaticBox-ru)

Cria uma caixa invisível que nunca se move, como uma parede ou um piso.

```pawn
native Physic:A3D_CreateStaticBox(
    Float:sizeX,
    Float:sizeY,
    Float:sizeZ,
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
| `Float:sizeX` | Tamanho no eixo X. |  |
| `Float:sizeY` | Tamanho no eixo Y. |  |
| `Float:sizeZ` | Tamanho no eixo Z. |  |
| `Float:x` | Posição no eixo X. |  |
| `Float:y` | Posição no eixo Y. |  |
| `Float:z` | Posição no eixo Z. |  |
| `Float:rx` | Rotação no eixo X. | `0.0` |
| `Float:ry` | Rotação no eixo Y. | `0.0` |
| `Float:rz` | Rotação no eixo Z. | `0.0` |
| `worldid` | Mundo virtual em que ela colide, ou `-1` para todos os mundos. | `-1` |
| `interiorid` | Interior a que ela pertence, ou `-1` para todos os interiores. | `-1` |

## Retorno

- O objeto com física.
- `INVALID_PHYSIC_ID` quando um tamanho não é positivo ou o mundo está cheio.

## Observações

Uma caixa invisível para paredes, pisos e tampos de mesa. Ela barra objetos com física e as consultas acham ela como `A3D_HIT_STATIC`. Jogadores e veículos passam através dela, porque o jogo não sabe que ela existe.

O quique dela começa em `1.0`, então ele não muda o quique do que bate nela. Um quique `0.0` anula qualquer quique nela, o que serve para o pano de uma mesa.

## Exemplo

Coloca o pano de uma mesa de sinuca, que impede as bolas de quicar.

```pawn
static
    Physic:gCloth
;

public OnGameModeInit() {
    gCloth = A3D_CreateStaticBox(2.2, 1.2, 0.1, 1700.0, -2500.0, 13.4);
    A3D_SetBounce(gCloth, 0.0);
    A3D_SetFriction(gCloth, 0.2);

    return 1;
}
```

## Relacionadas

- [A3D_CreateStaticCylinder](A3D_CreateStaticCylinder-pt-BR): Cria um cilindro em pé invisível que nunca se move, como uma coluna.
- [A3D_CreateArea](A3D_CreateArea-pt-BR): Cria quatro paredes em volta de um retângulo no chão.
- [A3D_CreateStaticObject](A3D_CreateStaticObject-pt-BR): Cria um objeto com física que nunca se move, com a forma da colisão de um modelo.
- [A3D_CreateZone](A3D_CreateZone-pt-BR): Cria uma zona em forma de caixa que avisa quando objetos com física móveis entram e saem dela.
