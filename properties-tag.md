**Description:** Tag that holds all the psystem properties. A property is a general piece of information relative to the particle system as a whole.

**Parent tag:** [psystem](https://github.com/tiagoddinis/ParticleSystem/wiki/psystem-tag)

**Child tags:** [position](https://github.com/tiagoddinis/ParticleSystem/wiki/position-tag), [rotation](https://github.com/tiagoddinis/ParticleSystem/wiki/rotation-tag), [scale](https://github.com/tiagoddinis/ParticleSystem/wiki/scale-tag), [lifetime](https://github.com/tiagoddinis/ParticleSystem/wiki/lifetime-tag), [numWorkGroups](https://github.com/tiagoddinis/ParticleSystem/wiki/numWorkGroups-tag)

| attribute | type | description
|-----------|------|-------------
| prefab | string | [the prefab attribute](https://github.com/tiagoddinis/ParticleSystem/wiki/the-prefab-attribute)

**Examples:**

```xml
1) 	<properties>
		<position ... />
		<rotation ... />
		<scale ... />
		<lifetime ... />
		<numWorkGroups ... />
	</properties>


2)  <properties prefab="prefabs/properties/virusProperties.xml" />
```