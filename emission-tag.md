**Description:** Tag that contains all emission event data.

**Parent tag:** [events](https://github.com/tiagoddinis/ParticleSystem/wiki/events-tag)

**Child tags:** [override](https://github.com/tiagoddinis/ParticleSystem/wiki/override-tag), [file](https://github.com/tiagoddinis/ParticleSystem/wiki/file-tag)

| attribute | type | description
|-----------|------|-------------
| prefab | string | [the prefab attribute](https://github.com/tiagoddinis/ParticleSystem/wiki/the-prefab-attribute)

**Examples:**

```xml
1)  <emission>
      <override ... />
      <file ... />
    </emission>


2)  <emission prefab="prefabs/emission/simpleEmissionPrefab.xml" />

```