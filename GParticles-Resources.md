A particle system can be viewed as a large collection of data that is processed following certain rules. In GParticles, this data can be stored in 3 different types of resources:

* <a name="buffers"/>**Buffers** - fixed size arrays of a certain element type. Their main use case is the representation of one property of the system particles (e.g., their lifetimes or velocity), each buffer index refering to a different particle. Buffers are also commonly used as a way to communicate between different particle systems;

* <a name="atomics"/>**Atomics** - unsigned integer hardware counters that can only be incremented, decremented and have its value read. Although their functionality is limited, atomics are very useful on such a parallel environment as the GPU is. We can use atomics to count processing iterations, alive particles or keep track of a buffer index, assuming its data is tightly packed;

* <a name="uniforms"/>**Uniforms** - global variables on the programs that process particle data, and have immutable value during the execution of one of such programs;

To load our projects with resources we declare their corresponding tags, [buffer](https://github.com/tiagoddinis/ParticleSystem/wiki/buffer-tag), [atomic](https://github.com/tiagoddinis/ParticleSystem/wiki/atomic-tag) and [uniform](https://github.com/tiagoddinis/ParticleSystem/wiki/uniform-tag), inside domain tags that tell GParticles how they should be initialized.

<a name="instance"/>
An [instance] resource refers to a property every particle of the project should have, and so, a new instance is created for every particle system. For example, if we define an [instance]() buffer named "_positions_" and 2 particle systems named "_ps1_" and "_ps2_", GParticles will load 2 buffers with names "_ps1_positions_" and "_ps2_positions_", each belonging to their corresponding system.

<a name="global"/>
A [global](https://github.com/tiagoddinis/GParticles/wiki/global-tag) resource does not belong to a particular system, can be accessed by all of them, and as such, has only one global instance.

Below is the resource configuration file used in every GParticles tutorial (located in the "_prefabs/resources/_" folder), a good example of how everything just described comes together:

```xml
<resources>
	<instance>
		<buffer name="lifetimes" elements=512 type="float" />
		<buffer name="lineLifetime" elements=512 type="float" />
		<buffer name="positions" elements=512 type="vec4" />
		<buffer name="lastPositions" elements=512 type="vec4" />
		<buffer name="velocities" elements=512 type="vec4" />
		<buffer name="colors" elements=512 type="vec4" />
		<buffer name="texCoords" elements=512 type="vec2"/>
		<buffer name="size" elements=512 type="float" />

		<atomic name="aliveParticles" />
		<atomic name="emissionAttempts" />

		<uniform name="maxParticles" type="float" value=10 />
		<uniform name="toCreate" type="float" value=500 />
		<uniform name="deltaTime" type="float" />
	</instance>


	<global>
		<atomic name="randomCounter" value=0 />

		<uniform name="mouseXY" type="vec2" />
	</global>
</resources>
```

None of the above resources is required a priori by a GParticles project, with the exception of the maxParticles uniform, which must be present to set [instance](https://github.com/tiagoddinis/GParticles/wiki/instance-tag) buffer sizes in an uniform way. Also, when using modules and templates (introduced in [Tutorial 2](https://github.com/tiagoddinis/GParticles/wiki/Tutorial-2:-Emission-and-Update)), we'll need to guarantee the resources they reference are available.

### <a name="headerGeneration"/>Header Generation

With the loading of a project, GParticles generates automatically all the required event headers, the glsl portions of code that declare the available inputs and variables on the shader. This process is based on the resource and collider configurations indicated on the xml files. Below is showcased an example of the generation of an update event header:

**Example file:** "_puddle.xml_"

```xml
<project>
	<resources>
		<instance>
			<buffer name="positions" elements=512 type="vec4" />
				...

			<atomic name="aliveParticles" />
				...

			<uniform name="maxParticles" type="float" value=10 />
				...
		</instance>
	</resources>

	<psystem name="puddle">
			...

		<colliders>
			<static type="sphere" x=15 y=0 z=-3 r=5 />
			<static type="sphere" x=0 y=-2 z=-3 r=1 />
			<static type="sphere" x=-3 y=-2 z=0 r=1 />
			<static type="plane" x=0 y=1 z=0 d=3 />
		</colliders>

			...
	</psystem>
</project>
```

**Example file:** final puddle update event shader, found inside "_/dumps_" as "_puddle_update_compute.glsl_"
```c++
	...

////////////////////////////////////////////////////////////////////////////////
// RESOURCES
////////////////////////////////////////////////////////////////////////////////

layout(binding = 0, offset = 0) uniform atomic_uint puddle_aliveParticles;
	...

layout(std430, binding = 9) buffer Puddle_positions
{
	vec4 puddle_positions[];
};
	...

uniform float puddle_maxParticles;
	...


const uint MAX_SPHERES = 3;
const vec4 spheres[MAX_SPHERES] =
{
	vec4(15.000000, 0.000000, -3.000000, 5.000000),
	vec4(0.000000, -2.000000, -3.000000, 1.000000),
	vec4(-3.000000, -2.000000, 0.000000, 1.000000)
};

const uint MAX_PLANES = 1;
const vec4 planes[MAX_PLANES] =
{
	vec4(0.000000, 1.000000, 0.000000, 3.000000)
};

	...
```

When unsure about what resources might be available for a function being defined, or simply having trouble debugging a certain event, we can always check the final generated file, found inside the "_/dumps_" folder.