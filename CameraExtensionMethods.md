# [`UModules::Camera2D`](Home) CameraExtensionMethods
_UModules.CameraExtensionMethods_
> Extension method container for working with basic Camera components (independent from CameraExtension)

## Methods
```C#
public static void SetWorldHeight(UnityEngine.Camera,System.Single)
```
> Set a camera's height in world units using the current distance from the XY plane

| parameters |    |
| ---------- | -- |
| `this Camera camera` | The target camera |
| `float height` | Total height of view rectangle on XY plane in world units |
---
```C#
public static void SetWorldHeight(UnityEngine.Camera,System.Single,System.Single)
```
> Set a camera's height in world using a given distance from the XY plane

| parameters |    |
| ---------- | -- |
| `this Camera camera` | The target camera |
| `float height` | Total height of view rectangle on XY plane in world units |
| `float distance` | Distance at which the height of the view rectangle is equal to the given height |
