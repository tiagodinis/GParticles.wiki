**Description:** Tag that contains all the render event data.

**Parent tag:** [events](https://github.com/tiagoddinis/ParticleSystem/wiki/events-tag)

**Child tags:** [override](https://github.com/tiagoddinis/ParticleSystem/wiki/override-tag), [rendertype](https://github.com/tiagoddinis/ParticleSystem/wiki/rendertype-tag), [vertfile](https://github.com/tiagoddinis/ParticleSystem/wiki/vertfile-tag), [geomfile](https://github.com/tiagoddinis/ParticleSystem/wiki/geomfile-tag), [fragfile](https://github.com/tiagoddinis/ParticleSystem/wiki/fragfile-tag)

| attribute | type | description
|-----------|------|-------------
| prefab | string | [the prefab attribute](https://github.com/tiagoddinis/ParticleSystem/wiki/the-prefab-attribute)

**Examples:**

```xml
1)	<render>
		<override ... />

		<rendertype ... />

		<vertfile ... />

		<geomfile ... />
		<geomfile ... />
		<geomfile ... />

		<fragfile ... />
	</render>


2)	<render prefab='prefabs/render/simplePointRender.xml' />
```