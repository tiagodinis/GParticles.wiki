**Description:** Tag that holds a file path of the event shader. This shader can be split in different files, in which case you can use multiple file tags to compose the final shader. The contents of every file are concatenated following the file tag order.

**Parent tag:** [emission](https://github.com/tiagoddinis/ParticleSystem/wiki/emission-tag), [update](https://github.com/tiagoddinis/ParticleSystem/wiki/update-tag), [collision](https://github.com/tiagoddinis/ParticleSystem/wiki/collision-tag), [vertexShader](https://github.com/tiagoddinis/ParticleSystem/wiki/vertexShader-tag), [geometryShader](https://github.com/tiagoddinis/ParticleSystem/wiki/geometryShader-tag), [fragmentShader](https://github.com/tiagoddinis/ParticleSystem/wiki/fragmentShader-tag)

**Child tags:** none

| attribute | type | description
|-----------|------|-------------
| path | string | the file's relative path

**Example:**

```xml
1)  <file path="shaders/rocketEffect/rocketEmitter.comp" />


2)  <file path="shaders/rocketEffect/rocketEmitter1.comp" />
    <file path="shaders/rocketEffect/rocketEmitter2.comp" />
```

