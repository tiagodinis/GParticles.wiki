This tutorial will cover how we can draw our particles in different ways with the render event.

As always, we make a copy of the previous [tutorial](https://github.com/tiagoddinis/GParticles/wiki/Tutorial-2:-Emission-and-Update) folder, changing every name reference to "_Tutorial_3_". Opening "_Tutorial_3.xml_", we expand the [render](https://github.com/tiagoddinis/GParticles/wiki/render-tag) tag, remove its [prefab attribute](https://github.com/tiagoddinis/GParticles/wiki/The-prefab-attribute) and add the referencing file tags. However, on the render event, GParticles requires we use specific tags for the file type we are referencing, instead of simply using [file](https://github.com/tiagoddinis/GParticles/wiki/file-tag) like before. The render event uses the OpenGL pipeline, supporting  vertex, geometry and fragment shaders as of right now. If you have no idea what these are or need a refresher, consider checking one of the following resources before continuing this tutorial:
* [lighthouse3D - OpenGL pipeline and shader tutorials](http://www.lighthouse3d.com/tutorials/glsl-tutorial/)
* [Learn OpenGL - Getting Started tutorials](http://learnopengl.com/#!Getting-started/Hello-Triangle)

Alright, moving on. Since we'll need a vertex and fragment shader, we add a [vertfile]() and [fragfile]() tags.

```xml
<render>
	<vertfile path="projects/Tutorial_3/render.vert" />
	<fragfile path="projects/Tutorial_3/render.frag"/>
</render>
```

Then we create the corresponding shader files:
```c++
// point.vert
void main()
{
	@lifetimesV = @lifetimes;
	@colorsV = @colors;
	gl_Position = projection * view * model * vec4(@positions.xyz, 1);
}

// point.frag
out vec4 fragColor;

void main()
{
	fragColor = @colorsV;
}
```

We declare a vec4 variable, fragColor, in the fragment shader so its value, which represents the pixel color, is drawn on our screen. Yet, there is no obligation to draw anything, we could pass any data to one of our resource buffers or into a framebuffer.

We just defined the functionality hidden by the [prefab attribute](https://github.com/tiagoddinis/GParticles/wiki/The-prefab-attribute), so there's nothing particulary amazing going on with the project when we run it. Craving for more, we'll explore the render event [rendertype](https://github.com/tiagoddinis/GParticles/wiki/rendertype-tag). This tag indicates the particles rendertype, which has a large impact on how they are represented on screen. The rendertype can be "point", "billboard" and "model", and if we do not use this tag, it defaults to "point". Also, the "billboard" and "model" rendertypes require an asset (image or 3d primitive) referenced through a file path.

We'll start with the "model" rendertype and draw our particles as spheres.

```xml
<render>
	<rendertype type="model" path="assets/models/sphere/sphere.obj"/>

	<vertfile path="projects/Tutorial_3/point.vert" />
	<fragfile path="projects/Tutorial_3/point.frag" />
</render>
```

Also realize that, besides the default resources, we are not using any other prefab. Yay, we are in control!