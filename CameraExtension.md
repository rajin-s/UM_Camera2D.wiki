# [`UModules::Camera2D`](Home) CameraExtension
_UModules.CameraExtension_
> Extended behavior for a 2D Camera.
Includes size and position manipulation, as well as view rectangle calculation.
Most properties are only relevant for perspective cameras and won't affect orthographic projecting cameras.
This setup assumes the camera is unrotated.

## Fields
```C#
private const float pullOutZoom
```
> The distance scale factor for a pull value of -1

---
```C#
private const float pullInZoom
```
> The distance scale factor for a pull value of 1

---
```C#
private Camera _camera
```
> Cached Camera component, if it has been gotten yet

---
```C#
private bool isMainCamera
```
> Is this component attached to the main camera? (Only one main camera can exist!)

---
```C#
private float _worldHeight
```
> The height of the camera view rectangle in world units

---
```C#
private float _baseDistance
```
> The base distance of the camera from the XY plane in world units

---
```C#
private float _zoomScale
```
> Scale factor for camera view rectangle size (1 is no zoom)

---
```C#
private float _pull
```
> Pull factor to change FOV and distance such that the view rectangle size remains the same

---
```C#
private Rect _rect
```
> World space view rectangle on the XY plane (not directly editable, set based on height, distance, and zoom)

---
```C#
public Camera Camera
```
> Property that will get and return the attached Camera component on first reference, then return cached value

---
```C#
public Rect WorldRect
```
> Publicly accessible world space view rectangle on the XY plane

---
```C#
public float WorldHeight
```
> Get the target height of the camera view rectangle in world units or set it and update position and fov accordingly

---
```C#
public float Zoom
```
> Get the zoom value of the camera or set it and update position and fov accordingly

---
```C#
public float Pull
```
> Get the pull value of the camera or set it and update position and fov accordingly

---
```C#
public Vector2 Pan
```
> Get or set the 2D position (panning) of the camera

## Methods
```C#
private void UpdateRect()
```
> Update the center of the view rectangle on the XY plane

---
```C#
private void UpdateProperties()
```
> Update the camera's position and fov based on height, distance, zoom, and pull

---
```C#
public override void Initialize()
```
> Configure main camera and set initial values on start

---
```C#
private void Update()
```
> Update the view rect on the XY plane at the beginning of each frame

---
```C#
private void OnValidate()
```
> Apply changes to properties in editor

---
```C#
private void OnDrawGizmos()
```
> Draw view rectangle on XY plane (faded)

---
```C#
private void OnDrawGizmosSelected()
```
> Draw view rectangle on XY plane (bright)

