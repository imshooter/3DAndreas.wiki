[English](A3D_OnStopped) | **Español** | [Português](A3D_OnStopped-pt-BR) | [Русский](A3D_OnStopped-ru)

Un objeto con física móvil quedó en reposo, o cayó por debajo de `3dandreas.floor` y se detuvo allí.

```pawn
public A3D_OnStopped(Physic:physicid, Float:x, Float:y, Float:z)
```

## Parámetros

| Parámetro | Descripción |
| --- | --- |
| `Physic:physicid` | Objeto con física que se detuvo. |
| `Float:x` | Posición en el eje X. |
| `Float:y` | Posición en el eje Y. |
| `Float:z` | Posición en el eje Z. |

## Observaciones

Un objeto se detiene cuando se movió menos de unos tres centímetros por segundo durante medio segundo, y se duerme. Cuando llega la llamada, el objeto que ven los jugadores ya está exactamente donde descansa el cuerpo. El callback vuelve a llegar cada vez que el objeto se detiene después de despertarse.

Un objeto que cae por debajo de `3dandreas.floor` se detiene allí y también lo llama, lo que atrapa lo que cae por el mapa o por su borde. Consulta [Configuración](Configuration-es).

Se llama en el script que creó el objeto, y es seguro destruir el objeto dentro de él.

## Ejemplo

Destruye lo que cayó fuera del mundo.

```pawn
public A3D_OnStopped(Physic:physicid, Float:x, Float:y, Float:z) {
    if (z < -50.0) {
        A3D_DestroyObject(physicid);
    }

    return 1;
}
```

## Relacionado

- [A3D_IsMoving](A3D_IsMoving-es): Si un objeto con física móvil está despierto, o si un objeto estático o una zona va de camino con `A3D_MoveObject`.
- [A3D_OnCollided](A3D_OnCollided-es): Un objeto con física móvil golpeó algo más rápido que su velocidad de colisión.
- [A3D_DestroyObject](A3D_DestroyObject-es): Destruye un objeto con física, un objeto estático o una zona, y el objeto global que lo muestra.
