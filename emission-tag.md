**Description:** Tag that contains all the emission event data.

**Parent tag:** [events](https://github.com/tiagoddinis/ParticleSystem/wiki/events-tag)

**Child tags:** [override](https://github.com/tiagoddinis/ParticleSystem/wiki/override-tag), [file](https://github.com/tiagoddinis/ParticleSystem/wiki/file-tag)

| attribute | type | description
|-----------|------|-------------
| iterationStep | uint | specifies the emission event iteration interval in milliseconds
| prefab | string | [the prefab attribute](https://github.com/tiagoddinis/ParticleSystem/wiki/the-prefab-attribute)

**Examples:**

```xml
1)	<emission iterationStep=0>
		<override ... />
		<file ... />
		<file ... />
	</emission>


2)	<emission iterationStep=100 prefab="prefabs/emission/simpleEmissionPrefab.xml" />
```