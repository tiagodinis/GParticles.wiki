**Description:** Tag that contains all the update event data.

**Parent tag:** [events](https://github.com/tiagoddinis/ParticleSystem/wiki/events-tag)

**Child tags:** [override](https://github.com/tiagoddinis/ParticleSystem/wiki/override-tag), [file](https://github.com/tiagoddinis/ParticleSystem/wiki/file-tag)

| attribute | type | description
|-----------|------|-------------
| iterationStep | uint | specifies the update event iteration interval in milliseconds
| prefab | string | [the prefab attribute](https://github.com/tiagoddinis/ParticleSystem/wiki/the-prefab-attribute)

**Examples:**

```xml
1)	<update iterationStep=0>
		<override ... />
		<file ... />
		<file ... />
	</update>


2)	<update iterationStep=20 prefab='prefabs/update/simpleUpdate.xml' />
```