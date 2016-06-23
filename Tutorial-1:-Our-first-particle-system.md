In this tutorial we'll learn how to set up a simple particle system with GParticles.

We start by creating a folder named "_/projects/Tutorial_1_" and, inside it, the project definition file, which we'll name "_Tutorial_1.xml_". After opening the file, we add a [project](https://github.com/tiagoddinis/ParticleSystem/wiki/project-tag) and [resources](https://github.com/tiagoddinis/ParticleSystem/wiki/resources-tag) tag, required in every GParticles project. Since we are making a basic particle system, we'll use [the prefab attribute](https://github.com/tiagoddinis/ParticleSystem/wiki/The-prefab-attribute) to reference a file that holds the **TODO: add link to default resources page** default resources like so:

```xml
<project>
	<resources prefab="prefabs/resources/defaultResources.xml"/>
</project>
```

The next step is defining the particle system itself. We add a [psystem](https://github.com/tiagoddinis/ParticleSystem/wiki/psystem-tag) tag with a name attribute, and two other required tags inside it: [properties](https://github.com/tiagoddinis/ParticleSystem/wiki/properties-tag) and [events](https://github.com/tiagoddinis/ParticleSystem/wiki/events-tag). 

```xml
	<psystem name="simple">
		<properties>
		</properties>

		<events>
		</events>
	</psystem>
```

It is important to note that both of these work as containers for other project configurations and allow the use of a [prefab attribute](https://github.com/tiagoddinis/ParticleSystem/wiki/The-prefab-attribute). Starting with the properties, we add the [position](https://github.com/tiagoddinis/ParticleSystem/wiki/position-tag), [rotation](https://github.com/tiagoddinis/ParticleSystem/wiki/rotation-tag), [scale](https://github.com/tiagoddinis/ParticleSystem/wiki/scale-tag) and [lifetime](https://github.com/tiagoddinis/ParticleSystem/wiki/lifetime-tag) tags. To increase the maximum number of particles in our system ("_prefabs/resources.xml_" sets it to 10), we'll use an [override](https://github.com/tiagoddinis/ParticleSystem/wiki/override-tag) tag and change the value of the uniform maxParticles to 500.

```xml
		<properties>
			<position x=0 y=0 z=-5 />
			<rotation x=1 y=0 z=0 angle=0 />
			<scale x=1 y=1 z=1 />
			<lifetime value=5 unit="seconds"/>
		</properties>

		<override type="uniform" name="maxParticles" value=500 />
```

Because working with events is a bit out of scope for this tutorial, we'll just use prefabs for all of them, making sure the prefab path is exactly like the one below:

```xml
		<events>
			<emission prefab="prefabs/emission/simpleEmissionPrefab.xml" />

			<update prefab="prefabs/update/simpleUpdatePrefab.xml" />

			<render prefab="prefabs/render/simpleRenderPrefab.xml" />
		</events>
```

All that is left for us to do now is declaring a GP_Manager object, that will hold our psystems, and load our project. Then, in our application main loop, we call the processParticles function to perform one iteration of particle data processing, passing in the view matrix.

```c++
GP_Manager gpManager;
GP_Loader::loadProject("projects/Tutorial_1/Tutorial_1.xml", gpManager.pSystems);

while(!quit)
{
    ...

    gpManager.processParticles(myCamera.getViewMatrix());

    ...
}
```

**TODO: Result gif**

There you go, [easy like sunday morning](https://www.youtube.com/watch?v=dQiZ-ElseyM&feature=youtu.be&t=2m02s).
If, however, you were unable to get the same result, be sure to take a look at the final xml file [here](https://github.com/tiagoddinis/ParticleSystem/wiki/Tutorial-1-Final-Shader).

---
**Exercises:**

* Try creating a prefab for your particle system properties (check [the prefab attribute](https://github.com/tiagoddinis/ParticleSystem/wiki/The-prefab-attribute) page if you haven't already); **TODO: Solution link**
* After exploring the properties XML documentation, can you alter the current particle system so that it dies after 10 seconds? Play around with the properties and override tags;  **TODO: Solution link**