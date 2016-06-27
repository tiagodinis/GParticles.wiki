**Description:** Tag that represents the override of a previously defined resource. This tag can be used inside an [event](https://github.com/tiagoddinis/GParticles/wiki/events-tag) tag or as a direct child of the [psystem](https://github.com/tiagoddinis/GParticles/wiki/psystem-tag) tag. As an [event](https://github.com/tiagoddinis/GParticles/wiki/events-tag) child, this tag indicates the override should happen every single time, just before the parent event is processed. As a direct child of [psystem](https://github.com/tiagoddinis/GParticles/wiki/psystem-tag), this tag indicates the override of resource at the beginning of a particle system's lifetime.

Currently, buffer overrides are not supported.

**Parent tag:** [psystem](https://github.com/tiagoddinis/ParticleSystem/wiki/psystem-tag), [emission](https://github.com/tiagoddinis/ParticleSystem/wiki/emission-tag), [update](https://github.com/tiagoddinis/ParticleSystem/wiki/update-tag), [collision](https://github.com/tiagoddinis/ParticleSystem/wiki/collision-tag), [render](https://github.com/tiagoddinis/ParticleSystem/wiki/render-tag)

**Child tags:** none

| attribute | type | description
|-----------|------|-------------
| type | string | resource type (atomic, uniform)
| name | string | resource name
| value | float | resource new value

**Examples:**

```xml
1)	<psystem name="rocket">
		<override type="uniform" name="toCreate" value=5 />
		<override type="uniform" name="maxParticles" value=500 />

		<properties>
			...
		</properties>

		<events>
			...
		</events>
	</psystem>


2)	<emission>
		<override type="atomic" name="rocket_emissionAttempts" value=0 />
			...
	</emission>
```