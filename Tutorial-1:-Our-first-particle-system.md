In this tutorial we'll learn how to set up a basic particle system with GParticles.

We start by creating a folder named "_/projects/Tutorial_1_" and the project definition file "_Tutorial_1.xml_" inside it. After opening the file, we add a project and resources tag, required in every GParticles project. Since we are making simple particle system, we'll stick to the default resources and use a [prefab attribute]() in the resources tag to reference a file that holds their definition:

```xml
<project>
	<resources prefab="prefabs/resources/defaultResources.xml"/>
</project>
```

Now we need to define the particle system itself. We add a [psystem]() tag with a name and two other required tags: properties and events. It is important to note that both of these tags work as containers for their corresponding configurations and support the use of a [prefab attribute]().

```xml
	<psystem name="simple">
		<properties>
		</properties>

		<events>
		</events>
	</psystem>
```

Next, we add some psystem properties: a [position](), [rotation](), [scale]() and [lifetime]().

```xml
		<properties>
			<position x=0 y=0 z=-5 />
			<rotation x=1 y=0 z=0 angle=0 />
			<scale x=1 y=1 z=1 />
			<lifetime value=5 unit="seconds"/>
		</properties>
```

Since events are a bit out of scope for this first tutorial, we will, yet again, use a [prefab attribute]() for every [psystem]() event.

```xml
		<events>
			<emission prefab="prefabs/emission/simpleEmissionPrefab.xml" />

			<update prefab="prefabs/update/simpleUpdatePrefab.xml" />

			<render prefab="prefabs/render/simpleRenderPrefab.xml" />
		</events>
```

There you go, easy like sunday morning.

---
**Exercises:**

* Explore the xml file documentation and find a way to alter this system, fiddling with the psystem properties, so that it dies after 10 seconds; **TODO: SOLUTION**
*  **TODO: SOLUTION**