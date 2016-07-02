GParticles allows extensibility at different abstraction levels.

The first level is the xml project definition file. There, we can alter the project configurations, [resource](https://github.com/tiagoddinis/GParticles/wiki/GParticles-Resources) values and quickly change between sets of particle system data and behaviour logic, using [prefab attributes](https://github.com/tiagoddinis/GParticles/wiki/The-prefab-attribute). This level of control, however, is dependent on previously developed implementations, and usually limits itself to small changes on particle properties (color, speed, lifetime, ...) and to the choice of logic presets (e.g., switching a particle system emission primitive from cone to sphere). Even so, this level of control is useful for prototyping particle systems, setting their base configuration and tweaking implementation exposed variables.

The next level of extensibility are the event function files. These define how the operations that should be applied to particles during the execution of a certain event occur. Sometimes they use auxiliary functions belonging to modules, which are files that contain a set of functions related to specific tasks and that are mostly independent between them. So far, these are the available modules and the tasks they provide functionality for:

* **utilities.glsl:** random number generation, construction of rotation matrixes and 3D spaces;
* **emission.glsl:** helper functions for data initialization (emission primitives, initial velocity, ...);
* **billboard.glsl:** billboard creation and manipulation (stretching, change in orientation, ...);

We can find these modules at the "_/App/modules_" folder. Their functions are commented out and indicate what they do.

As a final note regarding modules, realize that some modules have dependencies, which are indicated at the beggining of their file (example: billboard.glsl requires utilities.glsl is included first).

The event functions are called by templates, files that contain generic event logic, commonly reused between projects. Templates can be considered the final level of user controlled extensibility, giving us full control on what an event is and how it operates. Even though templates might be composed of multiple functions, unlike what happens with modules, they call each other and work as a cohesive logic construct. Currently, GParticles provides the following templates:

* **emissionMain.glsl:** manages and limits particle emission, taking into account the maximum number of particles the system allows and the number of particle to be emitted per iteration.

```c++
void main()
{
	// if maxParticles limit has been reached
	if (atomicCounter(@aliveParticles) >= @maxParticles)
		return;

	// if particle dead at this index, another might be allowed to be emitted
	if (@lifetimes[gid] <= 0)
	{
		// if max number of particles to be emitted on current iteration has
		// not been reached, call emission and emit a new particle
		if (atomicCounterIncrement(@emissionAttempts) < @toCreate)
		{
			atomicCounterIncrement(@aliveParticles);

			emission();
		}
	}
}
```

* **updateMain.glsl:** ages particles, decrementing the aliveParticles atomic if they have just died, otherwise calling the update function, to be defined on a separate file.

```c++
void main()
{
	// if particle is not alive
	if (@lifetimes[gid] <= 0)
		return;

	// age particle
	@lifetimes[gid] -= @deltaTime;

	// if particle just died
	if (@lifetimes[gid] <= 0)
	{
		@lifetimes[gid] = -1;
		atomicCounterDecrement(@aliveParticles);

		return;
	}
	
	update();
}
```

* **updateCollisionMain.glsl:** works the exact same way as **updateMain.glsl** but, in the event the particle is alive, a new function, `collision` is called after `update`. `collision` tests every particle against collider primitives defined on the xml project definition ([automatically generated](https://github.com/tiagoddinis/GParticles/wiki/Header-Generation) on the shader header), calling the corresponding functions if that is the case.

```c++
void collision()
{
	// check collisions with sphere primitives
	for (int i = 0; i < MAX_SPHERES; i++)
	{
		vec4 sphere = spheres[i];

		// there is a collision when the particle is "inside" the sphere volume
		if (distance(@positions[gid].xyz, sphere.xyz) < sphere.w )
		{
			vec3 normal = normalize(@positions[gid].xyz - sphere.xyz);
			vec3 collisionPoint = sphere.xyz + normal * sphere.w;

			sphereCollision(sphere, collisionPoint, normal);
		}
	}

	// check collisions with plane primitives
	for (int i = 0; i < MAX_PLANES; i++)
	{
		vec4 plane = planes[i];

		// calculating current and previous particle distance to plane
		vec3 vCurrent = plane.xyz * @positions[gid].xyz;
		vec3 vLast = plane.xyz * @lastPositions[gid].xyz;
		float currentDist = vCurrent.x + vCurrent.y + vCurrent.z + plane.w;
		float previousDist = vLast.x + vLast.y + vLast.z + plane.w;

		// there is a collision if point "passed through" the plane
		if (sign(currentDist) + sign(previousDist) == 0)
		{
			vec3 normal = normalize(-plane.xyz);
			// collisionPoint obtained by backtracking from the current position
			// by the velocity direction with the distance to plane as magnitude
			vec3 collisionPoint = @positions[gid].xyz;
			collisionPoint += normalize(@velocities[gid].xyz) * currentDist;

			planeCollision(plane, collisionPoint, normal, currentDist);
		}
	}
}

void main()
{
	...
	
	update();

	collision();
}
```

* **billboardMain.glsl:** calls the `transform` function, defined by us, that returns an array with four `vec4` elements representing the billboard quad corrdinates. These coordinates are then offsetted by the particle origin position and projected to screen space. The quad texture coordinates are also set.

```c++
layout(points) in;
layout(triangle_strip, max_vertices=4) out;

void main()
{	
    vec4 quad[4] = transform();

    // generate final vertex positions
    gl_Position = projection * (gl_in[0].gl_Position + quad[0]);
    @texCoordsG = vec2(0,0);
    EmitVertex();

    gl_Position = projection * (gl_in[0].gl_Position + quad[1]);
    @texCoordsG = vec2(0,1);
    EmitVertex();

    gl_Position = projection * (gl_in[0].gl_Position + quad[2]);
    @texCoordsG = vec2(1,0);
    EmitVertex();

    gl_Position = projection * (gl_in[0].gl_Position + quad[3]);
    @texCoordsG = vec2(1,1);
    EmitVertex();

    EndPrimitive();
}  
```
Every showcased template uses some of the [resources](https://github.com/tiagoddinis/GParticles/wiki/GParticles-Resources) described on the "_App/prefabs/resources/defaultResources.xml_" file. Beware that altering its configurations or simply not using it will likely break the normal execution of a template. We can however make our own templates, that are not dependent on those [resources](https://github.com/tiagoddinis/GParticles/wiki/GParticles-Resources).

Also note that, although we are free to do so, no tutorial or demo provided in GParticles required template changes.

In reality, modules and templates are files like any other. They are composed into the final shader and are not required to work like it was described above. However, this distribution of tasks can be a very useful convetion to follow while we learn GParticles. Also note that the order these files are referenced on the project definition file should be: Modules -> Event function files -> Templates;