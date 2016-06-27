**Description:** Tag that holds the definition of a [buffer](https://github.com/tiagoddinis/GParticles/wiki/GParticles-Resources#buffers) to load. A buffer is a 1 dimensional container of a given number of elements and type. Every type component defaults to 0 the buffer is first created.

**Parent tag:** [private](https://github.com/tiagoddinis/ParticleSystem/wiki/private-tag), [global](https://github.com/tiagoddinis/ParticleSystem/wiki/global-tag)

**Child tags:** none

| attribute | type | description
|-----------|------|-------------
| name      | string | the string that identifies the buffer
| type      | string | buffer element type (float, vec2 or vec4 )
| elements  | uint | number of elements of the indicated type

**Examples:**

```xml
1)  <buffer name="lifetimes" elements=512 type="float" />

2)  <buffer name="velocities" elements=10 type="vec4" />
```