We can view a particle system as a large collection of data that is processed following certain rules. In GParticles, this data can be stored in 3 different types of resources:
* Buffers - Buffers are fixed size arrays of a certain element type. Their main use case is the representation of one property of the system particles (e.g., their lifetimes or velocity), each buffer index refering to a different particle. Buffers are also commonly used as a way to communicate between diferent particle systems;
* Atomics - Atomics are unsigned int hardware counters that can only be incremented, decremented and have its value read. Although their functionality is limited, atomics are very useful on such a parallel environment as the GPU is. We can use atomics to count processing iterations, alive particles or keep track of the right buffer index to change if we wanted to emitt new particles in an orderly fashion, for example.
* Uniforms - Uniforms work as global variables on the programs that process particle data, being unable to change during the execution of one of such programs.

We load our project with resources by declaring their corresponding tags, [buffer](https://github.com/tiagoddinis/ParticleSystem/wiki/buffer-tag), [atomic](https://github.com/tiagoddinis/ParticleSystem/wiki/atomic-tag) and [uniform](https://github.com/tiagoddinis/ParticleSystem/wiki/uniform-tag), inside scope tags, indicating if the resource has a global or instance scope These indicate the resource scope, which can be



These tags must be declared inside

Resources are loato our project definition file through the .

Global resources or private resources.

Below is the resource configuration used in every GParticles tutorial, stored inside the "_prefabs/defaultResources.xml_" file, :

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

GParticles requires maxParticles. for modules amd templates (introduced in [Tutorial 2](https://github.com/tiagoddinis/GParticles/wiki/Tutorial-2:-Emission-and-Update)), but nothing will nreak as long as you have a maxParticles. EXPLAIN WHY: instance resource initialization. Do not be afraid to create prefabs with, as long as

### Changing data on the application side
 **TODO: tutorial 4 should have an example of this and reference this section**





