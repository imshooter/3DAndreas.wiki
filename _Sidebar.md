**[Home](Home)**

**Guides**

- [Installation](Installation)
- [Configuration](Configuration)
- [Physics objects](Physics-Objects)
- [Model settings](Model-Settings)
- [World queries](World-Queries)
- [The screen](Screen)
- [Routes](Routes)
- [Navigation mesh](Navigation-Mesh)
- [Tables of discs](Disc-Tables)
- [Map database](Map-Database)
- [Other components](Other-Components)
- [Coming from ColAndreas](Coming-from-ColAndreas)
- [Performance](Performance)

**Reference**

- [Functions](Functions)
- [Collision flags](Collision-Flags)
- [Hit types](Hit-Types)
- [Surfaces](Surfaces)
- [Vehicle parts](Vehicle-Parts)
- [Route types](Route-Types)
- [Turns](Turns)

**Functions**

<details>
<summary>Creating objects</summary>

- [A3D_CreateObject](A3D_CreateObject)
- [A3D_CreateSphere](A3D_CreateSphere)
- [A3D_CreateBox](A3D_CreateBox)
- [A3D_CreateStaticObject](A3D_CreateStaticObject)
- [A3D_CreateStaticBox](A3D_CreateStaticBox)
- [A3D_CreateStaticCylinder](A3D_CreateStaticCylinder)
- [A3D_CreateZone](A3D_CreateZone)
- [A3D_CreateZoneSphere](A3D_CreateZoneSphere)
- [A3D_CreateArea](A3D_CreateArea)
- [A3D_DestroyObject](A3D_DestroyObject)
- [A3D_IsValidObject](A3D_IsValidObject)

</details>

<details>
<summary>Motion</summary>

- [A3D_SetVelocity](A3D_SetVelocity)
- [A3D_GetVelocity](A3D_GetVelocity)
- [A3D_GetSpeed](A3D_GetSpeed)
- [A3D_GetMoveAngle](A3D_GetMoveAngle)
- [A3D_ApplyImpulse](A3D_ApplyImpulse)
- [A3D_ApplyImpulseAt](A3D_ApplyImpulseAt)
- [A3D_SetSpin](A3D_SetSpin)
- [A3D_GetSpin](A3D_GetSpin)
- [A3D_GetMass](A3D_GetMass)
- [A3D_SetAcceleration](A3D_SetAcceleration)
- [A3D_SetGravity](A3D_SetGravity)
- [A3D_SetRollingFriction](A3D_SetRollingFriction)
- [A3D_SetPlanar](A3D_SetPlanar)
- [A3D_IsMoving](A3D_IsMoving)
- [A3D_MoveObject](A3D_MoveObject)
- [A3D_StopObject](A3D_StopObject)

</details>

<details>
<summary>Placement</summary>

- [A3D_SetPosition](A3D_SetPosition)
- [A3D_GetPosition](A3D_GetPosition)
- [A3D_SetRotation](A3D_SetRotation)
- [A3D_GetRotation](A3D_GetRotation)
- [A3D_SetWorld](A3D_SetWorld)
- [A3D_GetWorld](A3D_GetWorld)
- [A3D_SetInterior](A3D_SetInterior)
- [A3D_GetInterior](A3D_GetInterior)

</details>

<details>
<summary>Behaviour</summary>

- [A3D_SetFriction](A3D_SetFriction)
- [A3D_SetBounce](A3D_SetBounce)
- [A3D_SetDamping](A3D_SetDamping)
- [A3D_SetBuoyancy](A3D_SetBuoyancy)
- [A3D_SetCollisions](A3D_SetCollisions)
- [A3D_GetCollisions](A3D_GetCollisions)
- [A3D_SetCollisionSpeed](A3D_SetCollisionSpeed)
- [A3D_SetSyncError](A3D_SetSyncError)

</details>

<details>
<summary>Display and data</summary>

- [A3D_GetObjectID](A3D_GetObjectID)
- [A3D_AttachDynamicObject](A3D_AttachDynamicObject)
- [A3D_SetExtra](A3D_SetExtra)
- [A3D_GetExtra](A3D_GetExtra)
- [A3D_HasExtra](A3D_HasExtra)
- [A3D_RemoveExtra](A3D_RemoveExtra)
- [A3D_GetStats](A3D_GetStats)

</details>

<details>
<summary>Rays</summary>

- [A3D_RayCast](A3D_RayCast)
- [A3D_RayCastNormal](A3D_RayCastNormal)
- [A3D_RayCastAll](A3D_RayCastAll)
- [A3D_IsLineOfSight](A3D_IsLineOfSight)
- [A3D_FindGround](A3D_FindGround)

</details>

<details>
<summary>Shapes</summary>

- [A3D_SweepSphere](A3D_SweepSphere)
- [A3D_SweepModel](A3D_SweepModel)
- [A3D_RestModel](A3D_RestModel)
- [A3D_PutDownModel](A3D_PutDownModel)
- [A3D_OverlapSphere](A3D_OverlapSphere)
- [A3D_OverlapBox](A3D_OverlapBox)
- [A3D_OverlapModel](A3D_OverlapModel)
- [A3D_IsModelColliding](A3D_IsModelColliding)
- [A3D_CreateExplosion](A3D_CreateExplosion)

</details>

<details>
<summary>Players, vehicles and actors</summary>

- [A3D_GetPlayersInSphere](A3D_GetPlayersInSphere)
- [A3D_GetPlayersInCone](A3D_GetPlayersInCone)
- [A3D_GetVehiclesInSphere](A3D_GetVehiclesInSphere)
- [A3D_GetActorsInSphere](A3D_GetActorsInSphere)
- [A3D_GetActorsInCone](A3D_GetActorsInCone)
- [A3D_GetPlayerTarget](A3D_GetPlayerTarget)

</details>

<details>
<summary>Map probes</summary>

- [A3D_IsPointInsideMap](A3D_IsPointInsideMap)
- [A3D_FindRandomPoint](A3D_FindRandomPoint)
- [A3D_PredictTrajectory](A3D_PredictTrajectory)

</details>

<details>
<summary>Screen</summary>

- [A3D_WorldToScreen](A3D_WorldToScreen)
- [A3D_ScreenToWorld](A3D_ScreenToWorld)
- [A3D_GetScreenTarget](A3D_GetScreenTarget)
- [A3D_IsPointOnScreen](A3D_IsPointOnScreen)
- [A3D_GetPlayersOnScreen](A3D_GetPlayersOnScreen)
- [A3D_GetVehiclesOnScreen](A3D_GetVehiclesOnScreen)
- [A3D_GetActorsOnScreen](A3D_GetActorsOnScreen)

</details>

<details>
<summary>Map objects</summary>

- [A3D_RemoveBuilding](A3D_RemoveBuilding)
- [A3D_RestoreBuilding](A3D_RestoreBuilding)

</details>

<details>
<summary>Water</summary>

- [A3D_GetWaterLevel](A3D_GetWaterLevel)
- [A3D_IsPointInWater](A3D_IsPointInWater)

</details>

<details>
<summary>Models and surfaces</summary>

- [A3D_GetModelBoundingBox](A3D_GetModelBoundingBox)
- [A3D_GetModelVisualBox](A3D_GetModelVisualBox)
- [A3D_GetModelRestRotation](A3D_GetModelRestRotation)
- [A3D_GetModelBoundingSphere](A3D_GetModelBoundingSphere)
- [A3D_GetModelPhysics](A3D_GetModelPhysics)
- [A3D_GetMaterialName](A3D_GetMaterialName)
- [A3D_GetMaterialFlags](A3D_GetMaterialFlags)

</details>

<details>
<summary>Rotations and offsets</summary>

- [A3D_EulerToQuaternion](A3D_EulerToQuaternion)
- [A3D_QuaternionToEuler](A3D_QuaternionToEuler)
- [A3D_GetSurfaceRotation](A3D_GetSurfaceRotation)
- [A3D_GetReflection](A3D_GetReflection)
- [A3D_GetOffsetPosition](A3D_GetOffsetPosition)
- [A3D_GetPositionOffset](A3D_GetPositionOffset)
- [A3D_GetOffsetRotation](A3D_GetOffsetRotation)
- [A3D_GetLookRotation](A3D_GetLookRotation)

</details>

<details>
<summary>Vehicles</summary>

- [A3D_GetVehicleOffsetPosition](A3D_GetVehicleOffsetPosition)
- [A3D_GetVehiclePositionOffset](A3D_GetVehiclePositionOffset)
- [A3D_GetVehiclePartPosition](A3D_GetVehiclePartPosition)
- [A3D_GetVehicleRestHeight](A3D_GetVehicleRestHeight)
- [A3D_FitVehicle](A3D_FitVehicle)

</details>

<details>
<summary>Routes</summary>

- [A3D_FindRoute](A3D_FindRoute)
- [A3D_DestroyRoute](A3D_DestroyRoute)
- [A3D_IsValidRoute](A3D_IsValidRoute)
- [A3D_GetRouteLength](A3D_GetRouteLength)
- [A3D_GetRouteTime](A3D_GetRouteTime)
- [A3D_GetRoutePointCount](A3D_GetRoutePointCount)
- [A3D_GetRoutePoint](A3D_GetRoutePoint)
- [A3D_GetRoutePoints](A3D_GetRoutePoints)
- [A3D_GetRouteTurnCount](A3D_GetRouteTurnCount)
- [A3D_GetRouteTurn](A3D_GetRouteTurn)
- [A3D_GetRouteProgress](A3D_GetRouteProgress)
- [A3D_MeasureRoute](A3D_MeasureRoute)
- [A3D_FindNearestByRoute](A3D_FindNearestByRoute)
- [A3D_GetNearestPathPoint](A3D_GetNearestPathPoint)

</details>

<details>
<summary>Route display</summary>

- [A3D_ShowRouteForPlayer](A3D_ShowRouteForPlayer)
- [A3D_HideRouteForPlayer](A3D_HideRouteForPlayer)
- [A3D_GetPlayerRoute](A3D_GetPlayerRoute)

</details>

<details>
<summary>Walking</summary>

- [A3D_IsWalkMeshLoaded](A3D_IsWalkMeshLoaded)
- [A3D_GetNearestWalkPoint](A3D_GetNearestWalkPoint)
- [A3D_GetRandomWalkPoint](A3D_GetRandomWalkPoint)
- [A3D_WalkRayCast](A3D_WalkRayCast)
- [A3D_FindWalkNode](A3D_FindWalkNode)
- [A3D_GetWalkNode](A3D_GetWalkNode)
- [A3D_GetWalkNodeLink](A3D_GetWalkNodeLink)

</details>

<details>
<summary>Tables of discs</summary>

- [A3D_CreateDiscTable](A3D_CreateDiscTable)
- [A3D_DestroyDiscTable](A3D_DestroyDiscTable)
- [A3D_IsValidDiscTable](A3D_IsValidDiscTable)
- [A3D_AddDiscWall](A3D_AddDiscWall)
- [A3D_AddDiscPocket](A3D_AddDiscPocket)
- [A3D_AddDisc](A3D_AddDisc)
- [A3D_SetDiscPosition](A3D_SetDiscPosition)
- [A3D_GetDiscPosition](A3D_GetDiscPosition)
- [A3D_SetDiscOnTable](A3D_SetDiscOnTable)
- [A3D_IsDiscOnTable](A3D_IsDiscOnTable)
- [A3D_RunDiscTable](A3D_RunDiscTable)
- [A3D_GetDiscStepCount](A3D_GetDiscStepCount)
- [A3D_GetDiscStep](A3D_GetDiscStep)

</details>

<details>
<summary>Callbacks</summary>

- [A3D_OnCollided](A3D_OnCollided)
- [A3D_OnStopped](A3D_OnStopped)
- [A3D_OnMoved](A3D_OnMoved)
- [A3D_OnEntered](A3D_OnEntered)
- [A3D_OnLeft](A3D_OnLeft)
- [A3D_OnRouteArrived](A3D_OnRouteArrived)
- [A3D_OnRouteLeft](A3D_OnRouteLeft)
- [A3D_OnRouteAdvanced](A3D_OnRouteAdvanced)

</details>
