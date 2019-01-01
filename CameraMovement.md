# [`UModules::Camera2D`](Home) CameraMovement
_UModules.CameraMovement_
> Camera movement driver script that uses CameraFocus and CameraArea to control motion.
Uses CameraExtension, CameraShake, CameraArea, and CameraFocus components attached to the same object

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
protected CameraShake shake
```
> The CameraShake component to use (can be null).
Always initialized to the component attached to the same object.

---
```C#
protected float panSpeed
```
> Base asymptotic speed for camera panning

---
```C#
protected float zoomSpeed
```
> Base asymptotic speed for camera zooming

---
```C#
protected Vector2 targetMovePosition
```
> Target position to move to, not counting camera shake to keep motion predictable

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

