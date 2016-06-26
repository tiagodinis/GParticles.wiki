Tutorial 4 covers how we can make particles interact with the world with collision detection. Here's our goal: create a system whose particles fall into the ground and bounce from it with decreased velocity.

After making a copy of the "/_Tutorial_3_" folder in the same directory and changing every reference to "Tutorial_4", we open the project xml file and define our colliders. Colliders are the primitives that we'll test particles against for collision. Lets start by adding a floor to our scene with the [colliders] tag, inside [psystem], right below our maxParticles uniform override, for example.

```xml
<colliders>
	<static type="plane" x=0 y=1 z=0 d=3 />
</colliders>
```

Notice we defined our floor with a [static] tag, since our collider will never change position (only this collider type is supported as of right now). Now, we need to change our "_updateMain.glsl_" reference to "_updateCollisionMain.glsl_", so we use a template file that includes the generic collision logic - every particle is tested against every primitive, and the appropriate collider function is called if there was a collision. We also need to reference the file with our collision functions, "_collision.glsl_".

```xml
<update>
	<file path="modules/utilities.glsl" />
	<file path="projects/Tutorial_4/update.glsl" />
	<file path="projects/Tutorial_4/collision.glsl" />
	<file path="templates/updateCollisionMain.glsl" />
</update>
```
Then, we move on to the function files. We increase our particles initial lifetime to 10 and add a gravity force to their velocity vector:

```c++
// emission.glsl
void emission()
{
	@lifetimes[gid] = 10;
	...
}

// update.glsl
void update()
{
	@velocities[gid].y -= 0.4 * @deltaTime;
	@positions[gid].xyz += @velocities[gid].xyz * @deltaTime;
}
```

Moving on to the "_collision.glsl_" file we add two functions: `sphereCollision` and `planeCollision`.

```c++
void sphereCollision()
{
	;
}

void planeCollision()
{
	@positions[gid].xyz = collisionPoint;
	@velocities[gid].xyz = reflect(@velocities[gid].xyz, normal) * 0.85;
}
```

Great. and in our `sphereCollision`we need to add

```c++
void sphereCollision()
{
	@colors[gid].xyz = vec3(0.9, 0.1, 0.1);
}

...
```

our "_collision.glsl_" file. Here,

beacuse the template references two functions we have to provide them:

Now Lets start by adding gravity and Change lifetime in emission

used as a trigger for actions or for actual psimulation of pshyical collisions, lets add another plane primitive, use plane data (position and stuff) to decide what to do.



Colliders dont have
Between our particle system origin and floor lets add a sphere collider and have an any particle that comes in contact with it change color.



Also understand that, apart from header generation **TODO add link**, colliders were implemented only with glsl by adding a simple function. We can create so many things this way.

---
**Exercises:**

* Create two particle systems that model so it looks better.


Starting from our model rendertype example, create a particle system where both spheres move in circles around the origin, changing colors after a full circle. Also, try to improve the particle looks by implementing the [Phong shading](https://en.wikipedia.org/wiki/Phong_shading) model.
* Find a way to make the billboard particle system rotate around itself. Experiment with the "_billboard.glsl_" functions and see if you can make them look better in regards to the particle system movement.
* How about choosing one particle to have a different color and propagate that color to other particles in close proximity?