# [`UModules::Camera2D`](Home) CameraWallFromBox
_UModules.CameraWallFromBox_
> A wall that blocks camera motion through the CameraArea and CameraMovement components (always axis-aligned).
Size and position are driven by a BoxCollider2D component.

## Fields
```C#
private static readonly Color gizmoColor
```
> The color to use for drawing CameraWallFromBox gizmos in the editor

---
```C#
private BoxCollider2D _box
```
> Cached BoxCollider2D component, if it has been gotten yet

---
```C#
private BoxCollider2D Box
```
> Property that will get and return the attached BoxCollider2D component on first reference, then return cached value

## Methods
```C#
protected override Rect CalculateWorldRect()
```
> Calculate the world-space rectangle of the wall.
Takes box collider values, position, and scale into account.

| parameters |    |
| ---------- | -- |
| _returns_ | The world-space rectangle of the wall |

---
```C#
private void OnDrawGizmos()
```
> Call DrawWallGizmo with CameraWallFromBox.gizmoColor

