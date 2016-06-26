**Description:** Tag that holds all the relevant information of a single particle system.

**Parent tag:** [project](https://github.com/tiagoddinis/ParticleSystem/wiki/project-tag)

**Child tags:** [properties](https://github.com/tiagoddinis/ParticleSystem/wiki/properties-tag), [events](https://github.com/tiagoddinis/ParticleSystem/wiki/events-tag), [override](https://github.com/tiagoddinis/ParticleSystem/wiki/override-tag)

| attribute | type | description
|-----------|------|-------------
| name      | string | the string that identifies the particle system
| prefab | string | [the prefab attribute](https://github.com/tiagoddinis/ParticleSystem/wiki/the-prefab-attribute)

**Examples:**

```xml
1)  <psystem>
      <override ... />
      <override ... />

      <properties>
        ...
      </properties>

      <events>
        ...
      </events>
    </psystem>


2)  <psystem prefab='prefabs/psystem/virusPuddle.xml' />
```