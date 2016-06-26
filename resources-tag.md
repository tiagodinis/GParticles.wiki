**Description:** The outer tag of the resources to load.

**Parent tag:** [project](https://github.com/tiagoddinis/ParticleSystem/wiki/project-tag)

**Child tags:** [instance](https://github.com/tiagoddinis/ParticleSystem/wiki/instance-tag), [global](https://github.com/tiagoddinis/ParticleSystem/wiki/global-tag)

| attribute | type | description
|-----------|------|-------------
| prefab | string | [the prefab attribute](https://github.com/tiagoddinis/ParticleSystem/wiki/the-prefab-attribute)

**Examples:**

```xml
1)  <resources>
      <private>
        ...
      </private>

      <global>
        ...
      </global>
    </resources>


2)  <resources prefab="prefabs/resources/defaultResources.xml"/>
```