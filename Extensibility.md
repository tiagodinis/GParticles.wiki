GParticles allows extensibility at different abstraction levels.

The first level is the xml definition file. There, we can alter the project configurations, [resource](https://github.com/tiagoddinis/GParticles/wiki/GParticles-Resources) values and, using [prefab attributes](https://github.com/tiagoddinis/GParticles/wiki/The-prefab-attribute), quickly change between sets of particle system data and behaviour logic. This level of control, however, is dependent on previously developed implementations, and usually limits itself to small changes on particle properties (color, speed, lifetimes, ...) and to the choice of logic presets (e.g., switching a particle system emission primitive from cone to sphere). Even so, this level of control is useful for prototyping particle systems, setting their base configuration and tweaking implementation exposed variables.

The next level are the event function files. These allow us to define the logic

With event functions it's possible to customize . These functions are called from


### Level 2: event functions
writing the event functions logic

### Level 3: Templates and Modules



## change xml variables, add more stuff (GParticles resources) and alter them in application side
reference The prefab attribute


## Files using templates and modules
function files, concatenation of everything




Templates are files that contain logic that is commonly reused between projects. GParticles comes with . Lets take a look at these files. Many of them use the defaultResources.xml prefab, using other resources might required the use of other templates,  or simply no use.

emissionMain.glsl:

updateMain.glsl: ages particle, checks if it died, updating the aliveParticles if that happened.

updateCollisionMain.glsl: a new function call in main (collision) that tests every particle against the collider primitives, calling the corresponding functions if that is the case.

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

billboardMain.glsl:

Modules are files that contain a bunch of functions, usually related to specific tasks, but that are mostly independent between them. This means that, unlike what tends to happen with templates, they are not a cohesive logic constructs. So far, these are the available modules:

* utilities.glsl: random number generation, construction of rotation matrixes and 3D spaces;
* emission.glsl: helper functions for data initialization (emission primitives and initial velocity);
* billboard.glsl: billboard creation and manipulation (stretching, change in orientation, ...);

It is important to note that some modules have dependencies (example: billboard.glsl requires utilities.glsl is included first).

In reality, templates and modules are files like any other. They are composed into the final shader and are not required to work like it was described above. However, this distribution of tasks can be a very useful convetion to follow while we learn GParticles. Also note that the order these files are referenced on the project definition file should be: Modules -> Event function files -> Templates;