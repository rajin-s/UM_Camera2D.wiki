# [`UModules::Camera2D`](Home) CameraFocus
_UModules.CameraFocus_
> Generic camera targeting component shared by all targeting implementations.
Used by the CameraMotion component to provide following behavior

## Fields
```C#
protected TargetItem baseTarget
```
> Target item that is always included in average calculation

---
```C#
protected List<TargetItem> activeTargets
```
> List of active targets to include in average calculation

---
```C#
protected DistanceCalculationMode calculationMode
```
> Should distance calculation be done relative to the base target or to the camera?
Note: Camera-relative distance calculation can cause motion to get stuck on one focal point.

## Methods
```C#
public TargetItem SetBaseTarget(UnityEngine.Transform,System.Single,System.Single,System.Single,System.Single)
```
> Set the values of the base target item

| parameters |    |
| ---------- | -- |
| `T? target` | Transform to always track |
| `T? weight` | Base weight |
| `T? speed` | Base movement speed |
| _returns_ | The base target item |
---
```C#
public TargetItem SetBaseTarget(UnityEngine.Transform)
```
> Set the base target item transform

| parameters |    |
| ---------- | -- |
| `T? target` | Transform to always track |
| _returns_ | The base target item |
---
```C#
public TargetItem AddTarget(UnityEngine.Transform,System.Single,System.Single,System.Single,System.Single,System.Single)
```
> Add a new target item to be included in average calculation

| parameters |    |
| ---------- | -- |
| `T? target` | Transform to track |
| `T? weight` | Weight of new target |
| `T? speed` | Speed to move toward new object |
| `T? maxDistance` | Max influence distance |
| _returns_ | The newly created target item |
---
```C#
public bool RemoveTarget(UnityEngine.Transform)
```
> Remove all targets with a given transform

| parameters |    |
| ---------- | -- |
| `T? target` | The transform to compare against |
| _returns_ | True if any targets were removed, false otherwise |
---
```C#
public virtual MovementTarget GetMovementTarget()
```
> Get the final target information based on some calculation (in child classes)

| _returns_ | A MovementTarget structure containing the target point and speed to move there |
