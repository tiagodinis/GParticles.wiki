**Description:** Tag that holds all the psystem events. An event is a processing step that composes the complete particle system iteration. Event processing order is emission -> update -> render.

**Parent tag:** [psystem](https://github.com/tiagoddinis/ParticleSystem/wiki/psystem-tag)

**Child tags:** [emission](https://github.com/tiagoddinis/ParticleSystem/wiki/emission-tag), [update](https://github.com/tiagoddinis/ParticleSystem/wiki/update-tag), [collision](https://github.com/tiagoddinis/ParticleSystem/wiki/collision-tag), [render](https://github.com/tiagoddinis/ParticleSystem/wiki/render-tag)

| attribute | type | description
|-----------|------|-------------
| prefab | string | [the prefab attribute](https://github.com/tiagoddinis/ParticleSystem/wiki/the-prefab-attribute)

**Examples:**

```xml
1)	<events>
		<emission>
			...
		</emission>

		<update>
			...
		</update>

		<render>
			...
		</render>
	</events>


2)	<events prefab="prefabs/flockingBehaviour.xml">
```