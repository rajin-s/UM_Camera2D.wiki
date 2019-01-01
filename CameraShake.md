# [`UModules::Camera2D`](Home) CameraShake
_UModules.CameraShake_
> Component for managing screenshake effects.null Used by the CameraMotion component to offset base motion.

## Fields
```C#
private float maxTrauma
```
> The amount of trauma required to reach maximum shake values

---
```C#
private CurveAsset intensityCurve
```
> Intensity scale from 0 to max trauma (at t=1)

---
```C#
private float shakeSpeed
```
> Speed at which noise field traveral happens.
Higher values result in faster shaking, lower values in a handheld camera feel.

---
```C#
private float decaySpeed
```
> Speed at which added traumas decay (units per second)

---
```C#
private float maxOffset
```
> Maximum offset (+/-) from original position that can occur as a result of camera shake

---
```C#
private float maxRotation
```
> Maximum rotation (+/-) that occur as a result of camera shake (degrees)

---
```C#
private Dictionary<string, Vector2> traumaSources
```
> All trauma sources, sorted with a name and value (with X and Y components)

---
```C#
private float t
```
> Current accumulated time value, used to sample noise

## Methods
```C#
T? AddTrauma(...)
```
> Add trauma with a given source name.

| parameters |    |
| ---------- | -- |
| `string sourceName` | Name to use to compare with existing trauma sources |
| `Vector2 amount` | Intensity of trauma in two dimensions (always positive) |
| `TraumaMode mode` | How should the new value interact with any existing values? |

---
```C#
T? AddTrauma(...)
```
> Add trauma to a "default" trauma source

| parameters |    |
| ---------- | -- |
| `Vector2 amount` | Intensity of trauma in two dimensions (always positive) |
| `TraumaMode mode` | How should the new value interact with any existing values? |

---
```C#
T? AddTrauma(...)
```
> Add trauma with a given source name.

| parameters |    |
| ---------- | -- |
| `string sourceName` | Name to use to compare with existing trauma sources |
| `float amount` | Intensity of trauma in both dimensions (always positive) |
| `TraumaMode mode` | How should the new value interact with any existing values? |

---
```C#
T? AddTrauma(...)
```
> Add trauma to a "default" trauma source

| parameters |    |
| ---------- | -- |
| `float amount` | Intensity of trauma in both dimensions (always positive) |
| `TraumaMode mode` | How should the new value interact with any existing values? |

---
```C#
private void Update()
```
> Accumulate time according to shakeSpeed

---
```C#
T? GetShake()
```
> Get the current translational and rotational shake values taking all sources into account

| parameters |    |
| ---------- | -- |
| _returns_ | Offset and rotation as a structure |

