A physics object is a body the component simulates. Scripts create three kinds:

| Kind | Created with | Moves | Players see |
| --- | --- | --- | --- |
| Moving object | [A3D_CreateObject](A3D_CreateObject), [A3D_CreateSphere](A3D_CreateSphere), [A3D_CreateBox](A3D_CreateBox) | Yes | A global object the component moves, or a streamer object |
| Static object | [A3D_CreateStaticObject](A3D_CreateStaticObject), [A3D_CreateStaticBox](A3D_CreateStaticBox), [A3D_CreateStaticCylinder](A3D_CreateStaticCylinder), [A3D_CreateArea](A3D_CreateArea) | No | Nothing |
| Zone | [A3D_CreateZone](A3D_CreateZone), [A3D_CreateZoneSphere](A3D_CreateZoneSphere) | No | Nothing |

Moving objects fall, roll, bounce and push each other. Static objects stand still and stop them. Zones stop nothing and report the moving objects that enter and leave them.

The map of the game is in the world from the start, together with every player on foot, vehicle and actor.

## Ids

Every kind shares one series of ids, tagged `Physic:`. `INVALID_PHYSIC_ID` means none. Ids are reused, so the next object created after a destroy may take the id of the destroyed one. Set the variables that kept an id to `INVALID_PHYSIC_ID` when the object goes.

An object belongs to the script that created it. Its callbacks are called in that script, and it is destroyed when that script unloads. Other scripts can still use its id.

Eight numbers can be kept on each object with [A3D_SetExtra](A3D_SetExtra), such as the item it stands for or the player who threw it.

## Shapes

| Created with | Shape when moving | Shape when static |
| --- | --- | --- |
| A model | The convex hull of its collision, or its only sphere or box | The exact collision, with the surface of each part |
| A sphere, a box or a cylinder | That shape | That shape |

A convex hull wraps the model like a sheet of plastic, so a hollow model moves as a solid block. A model with no collision in the [map database](Map-Database) cannot make a physics object.

## What players see

A moving object created with a model gets a global object of that model, which the component creates and moves. A global object shows in every virtual world, so for objects that belong to one world, create the body with the model `-1` and give it a streamer object of that world with [A3D_AttachDynamicObject](A3D_AttachDynamicObject).

Static objects and zones show nothing. Create the object players see yourself, at the same place.

The game knows nothing of the bodies. Players walk through static boxes and zones, and a ball that hits a player bounces off without pushing them.

## How the object follows its body

The component never sends a position on every step. It sends a move, the way `MoveObject` does, aimed at where the body will be `3dandreas.sync_horizon` seconds later, and works out where players see the object from it. A new move goes out when that place strays from the body by more than the sync error, or when the move has run its course while the body still moves. When the body falls asleep, the object is put exactly where it rests.

The sync error is `3dandreas.sync_error`, `0.1` metres by default, and [A3D_SetSyncError](A3D_SetSyncError) changes it for one object. Every update reaches each player who sees the object, so objects that must look exact cost more. A ball flying straight costs a few updates a second, and a ball that bounces costs one at each bounce. [A3D_GetStats](A3D_GetStats) counts the updates.

## The simulation

The world advances in fixed steps, 60 a second by default. Each tick of the server runs the steps due, at most four. Fast objects are swept along their path on every step, so they do not pass through thin walls.

An object falls asleep when it has moved less than about three centimetres a second for half a second. A sleeping object costs nothing and sends nothing. [A3D_OnStopped](A3D_OnStopped) is called then. A push, a hit by something awake or the removal of what it rests on wakes it again. An object that falls under `3dandreas.floor` is stopped there.

## Defaults

| Property | Moving objects | Static objects and zones | Map, players, vehicles and actors |
| --- | --- | --- | --- |
| Friction | `0.5` | `0.5` | `0.2` |
| Bounce | `0.3` | `1.0` | `1.0` |
| Linear damping | `0.1` | | |
| Angular damping | `0.3` | | |
| Gravity | `9.81` | | |
| Collides with | `A3D_COLLIDE_ALL` | Everything | Everything |
| Collision speed | `3dandreas.collision_speed` | | |
| Sync error | `3dandreas.sync_error` | | |

The friction of a contact is the square root of the product of both frictions, and its bounce the product of both bounces.

## Players, vehicles and actors

- A player on foot is an upright capsule 1.8 metres tall and 0.7 wide, centred on their position. A player in a vehicle is inside the box of the vehicle.
- A vehicle is a box the size of its model, turned with the rotation the server knows. `3dandreas.vehicles` set to `false` leaves vehicles out.
- An actor is a capsule like the one of a player.

They follow the server on every step and nothing pushes them. Moving objects bounce off them, and queries find them as `A3D_HIT_PLAYER`, `A3D_HIT_VEHICLE` and `A3D_HIT_ACTOR`. Their surfaces are `PED` for players and actors and `CAR` for vehicles.

## Virtual worlds

An object of one world collides with the bodies of that world and with those of every world, `-1`. Players, vehicles and actors are in their own world. The map belongs to every world, except for the map objects removed from one world with [A3D_RemoveBuilding](A3D_RemoveBuilding).

## Events

- [A3D_OnCollided](A3D_OnCollided): a moving object hit something at least as fast as its collision speed.
- [A3D_OnStopped](A3D_OnStopped): a moving object came to rest.
- [A3D_OnEntered](A3D_OnEntered) and [A3D_OnLeft](A3D_OnLeft): a moving object entered or left a zone.

Events are collected during a step and called after it, in the script that owns the object or the zone. Destroying objects inside them is safe.
