**Description:** Tag that contains the lifetime of the corresponding particle system.

**Parent tag:** [properties](https://github.com/tiagoddinis/ParticleSystem/wiki/properties-tag)

**Child tags:** none

| attribute | type | description
|-----------|------|-------------
| value | float | particle system's lifetime
| looping | bool | loop particle system after death

**Example:**

```xml
<lifetime limit=3 looping="false"/>
```