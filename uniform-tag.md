**Description:** Tag that holds the definition of an [unifom](https://github.com/tiagoddinis/GParticles/wiki/GParticles-Resources#uniforms) to load. Uniforms work as global variables on the programs that process particle data, and have immutable value during the execution of one of such programs. If their initial component values are not set, they default to 0.

**Parent tag:** [private](https://github.com/tiagoddinis/ParticleSystem/wiki/private-tag), [global](https://github.com/tiagoddinis/ParticleSystem/wiki/global-tag)

**Child tags:** none

| attribute | type | description
|-----------|------|-------------
| name      | string | the string that identifies the uniform
| type      | string | uniform type (uint, float, vec2, vec4 or mat4)
| value | float | uniform float value
| x | float | vector uniform x value
| y | float | vector uniform y value
| z | float | vector uniform z value
| w | float | vector uniform w value

Specifying mat4 components works the same as with vectors with the additional requirement of having to indicate the component line.

**Examples:**

```xml
1)  <uniform name="maxParticles" type="float" value=-10 />

2)  <uniform name="ligthDirection" type="vec4" x=0.3 y=0.1 z=0.3 w=0 />

3)  <uniform name="particlesScale" type="mat4" x1=0.3 y2=0.5 z3=0.3 w4=1 />
```