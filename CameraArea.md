# [`UModules::Camera2D`](Home) CameraArea
_UModules.CameraArea_
> Component to provide 2D collision-like behavior to a camera.
Requires a CameraExtension component on the same object and CameraWall components in the scene.

## Fields
```C#
private List<CameraWall> activeWalls
```
> The current set of active walls to consider in collision calculations

---
```C#
private CameraExtension _extension
```
> The attached CameraExtension after it has been cached

---
```C#
private CameraExtension Extension
```
> Get the attached CameraExtension component and cache the result if it hasn't already been

## Methods
```C#
public void AddWall(UModules.CameraWall)
```
> Add a wall to be considered in collision calculations

| parameters |    |
| ---------- | -- |
| `T? wall` | The wall to be added |
---
```C#
public void RemoveWall(UModules.CameraWall)
```
> Remove a wall from consideration in collision calculations.
Recommended if the wall is disabled or in a different part of the level, etc.

| parameters |    |
| ---------- | -- |
| `T? wall` | The wall to be removed |
---
```C#
T? GetOffset(UnityEngine.Vector2)
```
> Get the required offset from a position to ensure the camera view area is not overlapping any active walls

| parameters |    |
| ---------- | -- |
| `T? targetPoint` | The center of the camera view area |
| _returns_ | The offset from targetPoint at which point no overlaps are occuring |
