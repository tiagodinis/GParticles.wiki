**Description:** Tag that contains information regarding the type of rendering to present.

**Parent tag:** [render](https://github.com/tiagoddinis/ParticleSystem/wiki/render-tag)

**Child tags:** none

| attribute | type | description
|-----------|------|-------------
| type | string | render type (point, billboard, model)
| path | string | render type asset file path (not required for point type)


**Examples:**

```xml
1)	<rendertype type="point" />

2)	<rendertype type="billboard" path="assets/images/snow.png" />

3)	<rendertype type="model" path="assets/models/virus/virus.3ds" />
```