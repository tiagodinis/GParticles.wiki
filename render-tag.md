**Description:** Tag that contains all render event data.

**Parent tag:** [events](https://github.com/tiagoddinis/ParticleSystem/wiki/events-tag)

**Child tags:** [override](https://github.com/tiagoddinis/ParticleSystem/wiki/override-tag), [rendertype](https://github.com/tiagoddinis/ParticleSystem/wiki/rendertype-tag), [vertexShader](https://github.com/tiagoddinis/ParticleSystem/wiki/vertexShader-tag), [geometryShader](https://github.com/tiagoddinis/ParticleSystem/wiki/geometry-tag), [fragmentShader](https://github.com/tiagoddinis/ParticleSystem/wiki/fragmentShader-tag)

| attribute | type | description
|-----------|------|-------------
| prefab | string | [the prefab attribute](https://github.com/tiagoddinis/ParticleSystem/wiki/the-prefab-attribute)

**Examples:**

```xml
1)  <render>
      <override ... />

      <rendertype ... />

      <vertexShader>
        ...
      </vertexShader>

      <geometryShader>
        ...
      </geometryShader>

      <fragmentShader>
        ...
      </fragmentShader>
    </render>


2)  <render prefab='prefabs/simplePointRender.xml' />
```