# [`UModules::Camera2D`](Home) CameraFocus
_UModules.CameraFocus_
> Generic camera targeting component shared by all targeting implementations.
Used by the CameraMotion component to provide following behavior

## Fields
```C#
protected List<CameraFocalPoint> activeFocalPoints
```
> All currently active focal points

---
```C#
T? baseFocalPoint
```
> Base focal point to use as distance reference

---
```C#
protected DistanceCalculationMode calculationMode
```
> Should distance calculation be done relative to the base target or to the camera?
Note: Camera-relative distance calculation can cause motion to get stuck on one focal point.

---
```C#
T? BaseFocalPoint
```
> Public read-only reference to base focal point

## Methods
```C#
public void AddFocalPoint(...)
```
> Add a new focal point to be included in average calculation

| parameters |    |
| ---------- | -- |
| `CameraFocalPoint target` | CameraFocalPoint to track |

---
```C#
public bool RemoveFocalPoint(...)
```
> Remove a focal point from average calculation

| parameters |    |
| ---------- | -- |
| `CameraFocalPoint target` | CameraFocalPoint to remove |
| _returns_ | True if any targets were removed, false otherwise |

---
```C#
public virtual MovementTarget GetMovementTarget()
```
> Get the final target information based on some calculation (in child classes)

| parameters |    |
| ---------- | -- |
| _returns_ | A MovementTarget structure containing the target point and speed to move there |

