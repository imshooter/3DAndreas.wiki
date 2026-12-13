[English](A3D_DestroyObject) | **Español** | [Português](A3D_DestroyObject-pt-BR) | [Русский](A3D_DestroyObject-ru)

Destruye un objeto con física, un objeto estático o una zona, y el objeto global que lo muestra.

Los objetos con física que descansan sobre él se despiertan y caen.

```pawn
native bool:A3D_DestroyObject(Physic:physicid);
```

## Parámetros

| Parámetro | Descripción |
| --- | --- |
| `Physic:physicid` | Objeto con física que se destruye. |

## Devuelve

- `true` si se destruyó.
- `false` si `physicid` no es un objeto con física.

## Observaciones

El objeto global que creó el componente se destruye con el cuerpo. Un objeto del streamer dado con [A3D_AttachDynamicObject](A3D_AttachDynamicObject-es) no, porque pertenece al script.

Los ids se reutilizan. Después de destruir un objeto, el siguiente que se cree puede recibir el mismo id, así que pon en `INVALID_PHYSIC_ID` las variables que lo guardaban. Destruir `INVALID_PHYSIC_ID` no hace nada.

Todos los objetos que creó un script se destruyen cuando el script se descarga. Es seguro destruir un objeto dentro de sus propios callbacks.

## Ejemplo

Destruye cada objeto lanzado en cuanto queda en reposo.

```pawn
public A3D_OnStopped(Physic:physicid, Float:x, Float:y, Float:z) {
    A3D_DestroyObject(physicid);

    return 1;
}
```

## Relacionado

- [A3D_IsValidObject](A3D_IsValidObject-es): Si existe un objeto con física, un objeto estático o una zona.
- [A3D_CreateObject](A3D_CreateObject-es): Crea un objeto con física móvil con la forma de la colisión de un modelo, o como lo describe `models.json`.
- [A3D_OnStopped](A3D_OnStopped-es): Un objeto con física móvil quedó en reposo, o cayó por debajo de `3dandreas.floor` y se detuvo allí.
