[English](A3D_GetRouteTime) | **Español** | [Português](A3D_GetRouteTime-pt-BR) | [Русский](A3D_GetRouteTime-ru)

Tiempo que lleva una ruta, en segundos.

Los vehículos van a 36 metros por segundo en autopistas, a 22 en las demás carreteras y a 14 en las carreteras sin tráfico, y pierden el tiempo que cuestan los giros. Los barcos navegan a 15 metros por segundo y los peatones corren a 5.

```pawn
native Float:A3D_GetRouteTime(Route:routeid);
```

## Parámetros

| Parámetro | Descripción |
| --- | --- |
| `Route:routeid` | Ruta que se mide. |

## Devuelve

- El tiempo.
- `0.0` si la ruta no existe.

## Observaciones

El tiempo es una estimación para un conductor que respeta las velocidades de [Tipos de ruta](Route-Types-es) y pierde el tiempo que cuesta cada giro: dos segundos a la derecha, cinco a la izquierda y treinta para dar la vuelta. Los jugadores conducen más rápido en una ciudad vacía y más despacio en una llena, así que el tiempo sirve para comparar rutas y dar una idea de la espera más que como promesa.

## Ejemplo

```pawn
stock bool:InTimeFor(Route:routeid, seconds) {
    return A3D_GetRouteTime(routeid) <= float(seconds);
}
```

## Relacionado

- [A3D_GetRouteLength](A3D_GetRouteLength-es): Longitud de una ruta, en metros.
- [A3D_MeasureRoute](A3D_MeasureRoute-es): Mide la mejor ruta entre dos puntos sin guardarla, lo que es más rápido que encontrarla.
