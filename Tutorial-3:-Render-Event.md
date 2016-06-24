This tutorial will cover how we can draw our particles in different ways with the render event.

As always, we make a copy of the previous [tutorial](https://github.com/tiagoddinis/GParticles/wiki/Tutorial-2:-Emission-and-Update) folder, changing every name reference to "_Tutorial_3_". Opening "_Tutorial_3.xml_", we expand the [render](https://github.com/tiagoddinis/GParticles/wiki/render-tag) tag, remove its [prefab attribute](https://github.com/tiagoddinis/GParticles/wiki/The-prefab-attribute) and add the referencing file tags. Here, however, GParticles requires we use specific tags for the file type we are referencing, instead of simply using [file](https://github.com/tiagoddinis/GParticles/wiki/file-tag) like before. We'll keep writing small functions most of the time, but, on the render event, these functions will belong to a vertex, geometry or fragment shader, having an impact on certain aspects, such as variable names. If you have no idea what shaders are and how they are used in the OpenGL pipeline, consider checking one of the following resources before continuing this tutorial:
* [lighthouse3D - OpenGL pipeline and shader tutorials](http://www.lighthouse3d.com/tutorials/glsl-tutorial/)
* [Learn OpenGL - Getting Started tutorials](http://learnopengl.com/#!Getting-started/Hello-Triangle)

Alright. Since we'll need a vertex and fragment shader, we add the [vertfile](https://github.com/tiagoddinis/GParticles/wiki/vertfile-tag) and [fragfile](https://github.com/tiagoddinis/GParticles/wiki/fragfile-tag) tags.

```xml
<render>
	<vertfile path="projects/Tutorial_3/point.vert" />
	<fragfile path="projects/Tutorial_3/colorFrag.frag"/>
</render>
```

Then we create the corresponding files holding our functions. In the fragment shader we declare a vec4 variable (fragColor), so its value, representing the pixel color, is drawn to our screen. Yet, there is no obligation to draw anything. Instead, we could just pass data to one of our resource buffers or into a framebuffer we had defined.

```c++
// point.vert
void main()
{
	@colorsV = @colors;
	gl_Position = projection * view * model * @positions;
}

// point.frag
out vec4 fragColor;

void main()
{
	fragColor = @colorsV;
}
```

**TODO: result gif**

So far, we just defined the functionality hidden by the [prefab attribute](https://github.com/tiagoddinis/GParticles/wiki/The-prefab-attribute), so there's nothing particulary amazing going on if we run the project. And so, it is time for the render event [rendertype](https://github.com/tiagoddinis/GParticles/wiki/rendertype-tag) tag debut. This tag indicates the particle system rendertype, impacting how its particles are represented on screen. The rendertype can be "point", "billboard" and "model", defaulting to "point" if it is not explicitly defined. Also, the "billboard" and "model" rendertypes require an asset, an image and a 3d primitve, respectively, that is referenced through a file path.

We'll start with the "model" rendertype and draw our particles as spheres.

```xml
<render>
	<rendertype type="model" path="assets/models/sphere/sphere.obj"/>

	<vertfile path="projects/Tutorial_3/model.vert" />
	<fragfile path="projects/Tutorial_3/colorRender.frag" />
</render>
```

Because we are using this [rendertype](https://github.com/tiagoddinis/GParticles/wiki/rendertype-tag), after the header generation **TODO: add link to header generation**, our shader gains access to 3 new resources relative to every model vertex: vertexPosition, vertexNormal and texCoord. The names are pretty self-explanatory. If we want to draw a model on every instance of a particle we'll need to take into account every model vertex vertexPosition and offset it with the particle's own position, like so:

```c++
void main()
{
	@colorsV = @colors;
	vec4 surfacePointPos = vec4(vertexPosition,1) + @positions;
	gl_Position = projection * view * model * surfacePointPos;
}
```

Let's also change the maxParticles uniform override to 2, so we can see what's going on and have 2 two nice balls moving around.

```xml
<override type="uniform" name="maxParticles" value=2 />
```
**TODO: result gif**

What a sight. Now lets try the billboard rendertype. **TODO: talk about the beauty of billboards**.
We are going to use our particle position information and, with the help of a geometry shader, generate a quad. Geometry shaders allow us to process and generate 3D primitives**TODO:add link**. Tipically billboards always face the camera, but we can change that if we so desire.

```xml

```

Template very specific to billboards. The good thing about GParticles is that you can change this if you want, create your own templates.



---
**Exercises:**

* Starting from our model rendertype example with two spheres, create a particle system where they move in circles around the origin, changing colors after a full circle. Also try to improve our sphere particle looks by implementing the [Phong shading](https://en.wikipedia.org/wiki/Phong_shading) model.