Some tags have an optional prefab attribute. This attribute references another xml file with previously defined configurations for that tag. This promotes the reusability and readability of configurations throughout projects.

In case you want to use most of a prefab configuration with the exception of some elements, the tag with the prefab attribute can still be expanded with the desired information, which will cause the child tags in the main project file to override the corresponding tags in the prefab file.

The following tags can use the prefab attribute: [resources](https://github.com/tiagoddinis/ParticleSystem/wiki/resources-tag), [psystem](https://github.com/tiagoddinis/ParticleSystem/wiki/psystem-tag), [events](https://github.com/tiagoddinis/ParticleSystem/wiki/events-tag), [emission](https://github.com/tiagoddinis/ParticleSystem/wiki/emission-tag), [update](https://github.com/tiagoddinis/ParticleSystem/wiki/update-tag), [collision](https://github.com/tiagoddinis/ParticleSystem/wiki/collision-tag), [render](https://github.com/tiagoddinis/ParticleSystem/wiki/render-tag).

**What has precedence**

**Sometimes addition, sometimes overriding**

**Example 1:** Using the prefab attribute
```xml
>> myProject.xml
	<render prefab="prefabs/render/simpleRenderPrefab.xml" />

>> simpleRenderPrefab.xml
<prefab>
	<rendertype type="point" />

	<vertexShader>
         <file path="prefabs/simplePoint.vert" />
       </vertexShader>
       <fragmentShader>
         <file path="prefabs/simplePoint.frag"/>
       </fragmentShader>
     </prefab>
```
**Example 2:**  Overriding the fragment shader for a custom effect

```xml
>> myProject.xml
     <render prefab="prefabs/render/simpleRenderPrefab.xml" />
       <fragmentShader>
         <file path="shaders/customPoint.frag"/>
       </fragmentShader>
     </render>

>> simpleRenderPrefab.xml
     <prefab>
       <rendertype type="point" />
       
       <vertexShader>
         <file path="prefabs/simplePoint.vert" />
       </vertexShader>
       <fragmentShader>
         <file path="prefabs/simplePoint.frag"/>
       </fragmentShader>
     </prefab>
```