# [`UModules::Camera2D`](Home) CameraFocusMulti
_UModules.CameraFocusMulti_
> Camera targeting component that takes a weighted average of a set of influences.
Used by the CameraMotion component to provide smooth tracking of multiple targets

## Fields
```C#
protected CurveAsset distanceAttenuationCurve
```
> Curve to define how much a focal point should affect the camera over its max distance

## Methods
```C#
public override MovementTarget GetMovementTarget()
```
> Get the final movement target based on average of all target items

| parameters |    |
| ---------- | -- |
| _returns_ | A MovementTarget structure containing the target point and speed to move there |

