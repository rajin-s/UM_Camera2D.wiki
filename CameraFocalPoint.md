# [`UModules::Camera2D`](Home) CameraFocalPoint
_UModules.CameraFocalPoint_
> A single focal point for a 2D camera

## Fields
```C#
protected bool useMainCamera
```
> Should this focal point target the main camera?

---
```C#
protected CameraFocus targetCameraFocus
```
> CameraFocus component to affect (initializes to main camera if null or useMainCamera is true)

---
```C#
public float weight
```
> Influence weight for average calculations

---
```C#
public float maxDistance
```
> Max influence distance for average calculations

---
```C#
public float zoom
```
> Target zoom scale

---
```C#
public float pull
```
> Target pull value

---
```C#
public float speed
```
> Target speed scale

---
```C#
public float influenceScale
```
> Weight scale value (for animation, etc.)

---
```C#
private static readonly Color gizmoColor
```
> Base color to use when drawing editor gizmos

---
```C#
public bool IsActive
```
> Is this focal point currently being used by the target camera focus?

## Methods
```C#
public override void Initialize()
```
> Initialize targetCameraFocus reference to main camera if null. Note: Must happen after CameraExtension calls Initialize (which sets MainCamera values)

---
```C#
protected void OnEnable()
```
> Add the focal point to the current set of active points when it is enabled

---
```C#
protected void OnDisable()
```
> Remove the focal point from the current set of active points when it is disabled or destroyed

---
```C#
protected void OnDrawGizmosSelected()
```
> Draw an outline showing the max effect distance

