**Description:** Tag that contains the lifetime of the corresponding particle system. It is possible to specify the lifetime value in different time units and indicate if the particle system should be reset after the lifetime interval has passed. If not specified, the default time unit are seconds, and the looping attribute is set to true.

**Parent tag:** [properties](https://github.com/tiagoddinis/ParticleSystem/wiki/properties-tag)

**Child tags:** none

| attribute | type | description
|-----------|------|-------------
| value | float | particle system's lifetime
| unit | string | time unit of the lifetime value
| looping | bool | loop particle system after death

**Examples:**

```xml
1)	<lifetime value=3 unit="seconds" looping="true" />

2)	<lifetime value=700 unit="milliseconds" looping="false" />
```