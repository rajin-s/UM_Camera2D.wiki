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
protected CameraFocus.TargetItem targetInfo
```
> Target item info used by target camera focus component. Transform defaults to the attached transform if unset.
Note: the object is copied every time the focal point is activated.

---
```C#
public float Weight
```
> Public property to access target info weight

---
```C#
public float MaxDistance
```
> Public property to access target info max distance

---
```C#
public float Zoom
```
> Public property to access target info zoom

---
```C#
public float Pull
```
> Public property to access target info pull

---
```C#
public float Speed
```
> Public property to access target info speed

---
```C#
public bool IsActive
```
> Is this focal point currently being used by the target camera focus?

## Methods
```C#
public override void Initialize()
```
> Initialize targetCameraFocus reference to main camera if null.
Note: Must happen after CameraExtension calls Initialize (which sets MainCamera values)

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

