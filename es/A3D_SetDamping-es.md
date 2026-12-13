[English](A3D_SetDamping) | **Español** | [Português](A3D_SetDamping-pt-BR) | [Русский](A3D_SetDamping-ru)

Fija lo rápido que un objeto con física móvil pierde velocidad y giro por sí solo.

```pawn
native bool:A3D_SetDamping(Physic:physicid, Float:linear, Float:angular);
```

## Parámetros

| Parámetro | Descripción |
| --- | --- |
| `Physic:physicid` | Objeto con física que se cambia. |
| `Float:linear` | Pérdida de velocidad. Empieza en `0.1`. |
| `Float:angular` | Pérdida de giro. Empieza en `0.3`. |

## Devuelve

- `true` si se fijó la amortiguación.
- `false` si `physicid` no es un objeto con física móvil.

## Observaciones

La amortiguación quita una parte de la velocidad cada segundo, como la resistencia del aire. Con una amortiguación lineal de `0.1`, un objeto pierde cerca de una décima de su velocidad por segundo. La velocidad perdida crece con la velocidad, así que la amortiguación frena mucho más a los objetos rápidos que a los lentos. Para objetos que deben detenerse a ritmo constante sobre el suelo, usa [A3D_SetRollingFriction](A3D_SetRollingFriction-es).

[A3D_GetModelPhysics](A3D_GetModelPhysics-es) da la amortiguación lineal que usa el juego para un modelo.

## Ejemplo

Una pluma que baja flotando despacio.

```pawn
stock Physic:DropFeather(Float:x, Float:y, Float:z) {
    new const
        Physic:feather = A3D_CreateSphere(-1, 0.05, x, y, z, 0.01)
    ;

    A3D_SetDamping(feather, 3.0, 3.0);

    return feather;
}
```

## Relacionado

- [A3D_SetRollingFriction](A3D_SetRollingFriction-es): Frena un objeto con física móvil una cantidad constante, como una bola que rueda sobre un paño.
- [A3D_SetBuoyancy](A3D_SetBuoyancy-es): Hace que un objeto con física móvil flote en el agua del mapa.
- [A3D_GetModelPhysics](A3D_GetModelPhysics-es): Encuentra cómo mueve el juego un modelo que se puede derribar, como un cubo de basura o una caja, en los valores que reciben las natives de este include.
