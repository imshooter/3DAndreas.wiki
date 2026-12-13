[English](Navigation-Mesh) | **Español** | [Português](Navigation-Mesh-pt-BR) | [Русский](Navigation-Mesh-ru)

`scriptfiles/3dandreas/navmesh.db` dice por dónde puede caminar un peatón en todo el mapa y en los interiores: el suelo, los pisos, las escaleras, los puentes y los tejados, rodeando edificios, paredes y vallas. Es opcional. Con ella, las caminatas empiezan y terminan donde están los puntos, las caminatas cortas toman el camino más corto, y [A3D_GetNearestWalkPoint](A3D_GetNearestWalkPoint-es), [A3D_GetRandomWalkPoint](A3D_GetRandomWalkPoint-es) y [A3D_WalkRayCast](A3D_WalkRayCast-es) responden. Sin ella, esas natives fallan y las caminatas se quedan en los caminos.

![La malla de navegación alrededor de Grove Street](https://raw.githubusercontent.com/imshooter/3DAndreas/main/docs/routes/navmesh.png)

La malla alrededor de Grove Street: los polígonos azules son por donde puede caminar un peatón, los huecos oscuros son edificios, paredes y objetos estacionados, los polígonos más claros están más altos, y las líneas verdes y naranjas son los caminos y las carreteras del juego.

## El caminante

La malla se construye para una persona de 1,8 metros de alto que se mantiene a 35 centímetros de las paredes, sube escalones de hasta 45 centímetros y sube pendientes de hasta 45 grados. El agua de más de un metro de profundidad queda fuera, y el agua poco profunda de la orilla de una playa no.

## Memoria y carga

La versión publicada tiene 20.695 baldosas de 38,4 metros y 288.276 polígonos, en un archivo de 60 MB. El componente la lee en un hilo propio al arrancar el servidor, en cerca de medio segundo, y con ella el servidor ocupa unos 65 MB más de memoria. Una pregunta hecha antes de que se lea el archivo espera a que termine.

## Construirla

`navbuild` se compila junto con el componente. Lee la [base de datos del mapa](Map-Database-es) y escribe la malla:

```
navbuild world.db navmesh.db --threads 4
```

Construye las baldosas en tantos hilos como indique `--threads`, todos los núcleos si se omite, y tarda cerca de un minuto para todo el mapa con cuatro hilos. Después, el archivo va a `scriptfiles/3dandreas`, o `3dandreas.navmesh` apunta a él. Consulta [Configuración](Configuration-es).

| Opción | Descripción |
| --- | --- |
| `--threads n` | Hilos que construyen las baldosas. |
| `--area minX minY maxX maxY` | Construye solo las baldosas dentro del rectángulo, para una prueba rápida. |
| `--cell size` | Tamaño de las celdas en las que se corta la colisión, `0.2` metros por defecto. Celdas más grandes dan un archivo más pequeño, con menos detalle junto a paredes y puertas. |
| `--detail distance error` | Cada cuánto se toma la altura sobre un polígono y cuánto puede alejarse del suelo, `4` y `0.5` metros por defecto. |
| `--simplify error length` | Cuánto puede alejarse de las paredes el contorno de un polígono, y la arista más larga, `2` y `24` metros por defecto. |
| `--region cells` | El lado del área más pequeña que se conserva, en celdas, `16` por defecto. Las áreas más pequeñas, como la parte de arriba de los muros, quedan fuera. |
| `--dump file` | Escribe los polígonos como texto, para herramientas que los dibujan. |

## Cómo se hace

[Recast](https://github.com/recastnavigation/recastnavigation) corta la colisión del mapa en celdas de 20 centímetros, conserva las celdas donde una persona puede estar de pie y caber, quita las celdas bajo agua profunda y las demasiado cercanas a una pared, y convierte el resto en polígonos, baldosa por baldosa. Después, [Detour](https://github.com/recastnavigation/recastnavigation) encuentra caminos a través de los polígonos, de baldosa en baldosa.

## Límites

- La malla es el mapa del juego. Los objetos que crean los scripts y los edificios quitados con [A3D_RemoveBuilding](A3D_RemoveBuilding-es) no la cambian.
- Los interiores están en el cielo, sobre la ciudad, y sus puertas no llevan a ninguna parte del mundo, así que una caminata nunca pasa de una calle a un interior.
- Los tejados están en la malla, pero una caminata solo llega a ellos donde hay escaleras o rampas que suben.
