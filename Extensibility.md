GParticles allows extensibility at different abstraction levels.

The first level is the xml definition file. There, we can alter the project configurations, [resource](https://github.com/tiagoddinis/GParticles/wiki/GParticles-Resources) values and quickly change between sets of particle system data and behaviour logic, using [prefab attributes](https://github.com/tiagoddinis/GParticles/wiki/The-prefab-attribute). This level of control, however, is dependent on previously developed implementations, and usually limits itself to small changes on particle properties (color, speed, lifetime, ...) and to the choice of logic presets (e.g., switching a particle system emission primitive from cone to sphere). Even so, this level of control is useful for prototyping particle systems, setting their base configuration and tweaking implementation exposed variables.

The next level of exetensibility are the event function files, which hold the implementation of functions called by templates. 

With event functions it's possible to customize . These functions are called from


Templates are files that contain commonly reused logic between projects. Lets take a look at these files:

emissionMain.glsl:

**updateMain.glsl:** ages particles, checks if they have just died, decrementing the aliveParticles atomic in that case, or calling the update function (to be defined on a separate file) if the particle is still alive.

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

**updateCollisionMain.glsl:** works the exact same way as **updateMain.glsl** but, in the event the particle is alive, a new function, `collision` is called after `update`. `collision` tests every particle against collider primitives defined on the xml project definition ([automatically generated](https://github.com/tiagoddinis/GParticles/wiki/Header-Generation) on the shader header), calling the corresponding functions if that is the case.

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

billboardMain.glsl:


Every template showcased uses some [resources] described on the defaultResources.xml prefab. So beware when altering or simply not using that file, as it might very well break the normal execution of a template.

Modules are files that contain a bunch of functions, usually related to specific tasks, that are mostly independent between them. This means that, unlike what tends to happen with templates, they are not a cohesive logic constructs. So far, these are the available modules:

FUNCTIONS ARE COMMENTED AND ARE EASY TO UNDERSTAND

* utilities.glsl: random number generation, construction of rotation matrixes and 3D spaces;
* emission.glsl: helper functions for data initialization (emission primitives and initial velocity);
* billboard.glsl: billboard creation and manipulation (stretching, change in orientation, ...);

It is important to note that some modules have dependencies (example: billboard.glsl requires utilities.glsl is included first).

In reality, modules and templates are files like any other. They are composed into the final shader and are not required to work like it was described above. However, this distribution of tasks can be a very useful convetion to follow while we learn GParticles. Also note that the order these files are referenced on the project definition file should be: Modules -> Event function files -> Templates;