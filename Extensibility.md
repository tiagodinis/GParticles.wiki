GParticles allows extensibility at three different abstraction levels.

The first level is the xml definition file. There, we can alter the project configurations, [resource](https://github.com/tiagoddinis/GParticles/wiki/GParticles-Resources) values and, using [prefab attributes](https://github.com/tiagoddinis/GParticles/wiki/The-prefab-attribute), quickly change between sets of particle system data and behaviour logic. This level of control, however, is dependent on previously developed implementations, and usually limits itself to small changes on particle properties (color, speed, lifetimes, ...) and to the choice of logic presets (e.g., switching a particle system emission primitive from cone to sphere). Even so, this level of control is useful for prototyping particle systems, setting their base configuration and tweaking implementation exposed variables.

The second level are the event functions.


### Level 2: event functions
writing the event functions logic

### Level 3: Templates and Modules



## change xml variables, add more stuff (GParticles resources) and alter them in application side
reference The prefab attribute


## Files using templates and modules
function files, concatenation of everything


In reality these files have no obligtaion to work like this, but it is the advised distribution of tasks.

Templates are files that contain logic that is commonly reused between projects. GParticles comes with . Lets take a look at these files. Many of them use the defaultResources.xml prefab, using other resources might required the use of other templates,  or simply no use.

emissionMain.glsl:

updateMain.glsl: ages particle, checks if it died, updating the aliveParticles if that happened.

updateCollisionMain.glsl: a new function call in main (collision) that tests every particle against the collider primitives, calling the corresponding functions if that is the case.

billboardMain.glsl:

Modules are files that contain a bunch of functions, usually related to specific tasks, but that are mostly independent between them, meaning they are not a cohesive logic construct, unlike what tends to happen with templates. Some modules have dependencies with other modules (example: billboard.glsl requires utilities.glsl).

