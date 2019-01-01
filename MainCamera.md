# [`UModules::Camera2D`](Home) MainCamera
_UModules.MainCamera_
> Singleton container for main camera setup
Values set by CameraExtension

## Fields
```C#
private const string mainCameraTag
```
> Main Camera tag

---
```C#
public static Camera Camera
```
> Camera component of main camera

---
```C#
public static CameraExtension Extension
```
> CameraExtension component of main camera

---
```C#
public static CameraFocus Focus
```
> CameraFocus component of main camera

---
```C#
public static CameraArea Area
```
> CameraArea component of main camera

---
```C#
public static CameraArea Shake
```
> CameraShake component of main camera

## Methods
```C#
public static void Set(...)
```
> Set the main camera based on a given camera extension script

| parameters |    |
| ---------- | -- |
| `CameraExtension cameraExtension` | The camera extension script attached to the new main camera |

