# [`UModules::Camera2D`](Home) CameraMovement
_UModules.CameraMovement_
> Camera movement driver script that uses CameraFocus and CameraArea to control motion.
Uses CameraExtension, CameraArea, and CameraFocus components attached to the same object

## Fields
```C#
protected CameraExtension extension
```
> The CameraExtension component to use.
Always initialized to the component attached to the same object.

---
```C#
protected CameraFocus focus
```
> The CameraFocus component to use (can be null).
Always initialized to the component attached to the same object.

---
```C#
protected CameraArea area
```
> The CameraArea component to use (can be null).
Always initialized to the component attached to the same object.

---
```C#
protected float baseSpeed
```
> Base asymptotic speed for camera motion

## Methods
```C#
public override void Initialize()
```
> Get CameraFocus and CameraArea components

---
```C#
protected void LateUpdate()
```
> Update the camera's properties through CameraExtension

