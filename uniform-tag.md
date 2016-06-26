**Description:** Tag that holds the definition of an unifom to load. Uniforms work as global variables on the programs that process particle data, and have immutable value during the execution of one of such programs;

**Parent tag:** [private](https://github.com/tiagoddinis/ParticleSystem/wiki/private-tag), [global](https://github.com/tiagoddinis/ParticleSystem/wiki/global-tag)

**Child tags:** none

| attribute | type | description
|-----------|------|-------------
| name      | string | the string that identifies the uniform
| type      | string | uniform type (float, vec2 or vec4 )
| value | float | uniform float value
| x | float | vector uniform x value
| y | float | vector uniform y value
| z | float | vector uniform z value
| w | float | vector uniform w value

**Examples:**

```xml
1)  <uniform name="maxParticles" type="float" value=10 />

2)  <uniform name="ligthDirection" type="vec4" x=0.3 y=0.1 z=0.3 w=0/>
```