# [`UModules::Camera2D`](Home) CameraWall
_UModules.CameraWall_
> A wall that blocks camera motion through the CameraArea and CameraMovement components (always axis-aligned)

## Fields
```C#
private static readonly Color gizmoColor
```
> The color to use for drawing CameraWall gizmos in the editor

---
```C#
protected bool blockMainCamera
```
> Should this wall block the main camera?

---
```C#
protected CameraArea targetCameraArea
```
> CameraArea component to affect (initializes to main camera if null or blockMainCamera is true)

---
```C#
public WallMode mode
```
> How should this wall affect camera motion?

---
```C#
protected Rect rect
```
> Axis aligned bounding box of wall

---
```C#
public Rect WorldRect
```
> Property to access Rect given by CalculateWorldRect()

## Methods
```C#
protected virtual Rect CalculateWorldRect()
```
> Calculate the world-space rectangle of the wall.
Takes position and scale into account.

| parameters |    |
| ---------- | -- |
| _returns_ | The world-space rectangle of the wall |

---
```C#
public override void Initialize()
```
> Initialize targetCameraArea reference to main camera if null or blockMainCamera is true.
Note: Must happen after CameraExtension calls Initialize (which sets MainCamera values)

---
```C#
protected void OnEnable()
```
> Add the wall to the current set of active walls when it is enabled

---
```C#
protected void OnDisable()
```
> Remove the wall from the current set of active walls when it is disabled

---
```C#
protected void DrawWallGizmo(...)
```
> Draw an editor gizmo for a wall with a given base color

| parameters |    |
| ---------- | -- |
| `T? color` | Base color to draw wall |

---
```C#
private void OnDrawGizmos()
```
> Call DrawWallGizmo with CameraWall.gizmoColor

