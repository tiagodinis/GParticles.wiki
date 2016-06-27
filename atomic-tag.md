**Description:** Tag that holds the definition of an [atomic](https://github.com/tiagoddinis/GParticles/wiki/GParticles-Resources#atomics) to load. Atomics are unsigned int hardware counters that can only be incremented, decremented and have its value read. If their initial value is not specified, it defaults to 0.

**Parent tag:** [private](https://github.com/tiagoddinis/ParticleSystem/wiki/private-tag), [global](https://github.com/tiagoddinis/ParticleSystem/wiki/global-tag)

**Child tags:** none

| attribute | type | description
|-----------|------|-------------
| name      | string | the string that identifies the atomic
| value | uint | atomic initial value

**Example:**

```xml
<atomic name="aliveParticles" value=0 />
```