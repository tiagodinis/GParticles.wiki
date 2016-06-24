This tutorial will cover how we can draw our particles in different ways with the render event.

As we have been doing, we copy the previous [tutorial](https://github.com/tiagoddinis/GParticles/wiki/Tutorial-2:-Emission-and-Update) folder, changing every name reference to "_Tutorial_3_". Opening the "_Tutorial_3.xml_" file, we expand the [render](https://github.com/tiagoddinis/GParticles/wiki/render-tag) tag, remove its [prefab attribute](https://github.com/tiagoddinis/GParticles/wiki/The-prefab-attribute) and add the referencing file tags. However, on the render event, GParticles requires we use specific tags for the file type we are referencing, instead of simply using [file](https://github.com/tiagoddinis/GParticles/wiki/file-tag) like we did before. The render event uses the OpenGL pipeline, supporting  vertex, geometry and fragment shaders as of right now. If you have no idea what these are, or need a refresher, consider checking one of the following resources before continuing with this tutorial:
* [lighthouse3D - OpenGL pipeline and shader tutorials](http://www.lighthouse3d.com/tutorials/glsl-tutorial/)
* [Learn OpenGL - Getting Started tutorials](http://learnopengl.com/#!Getting-started/Hello-Triangle)

Alright

 Since we'll be using a vertex and 



a [vertfile]() and [fragfile]() tags.

```xml
<render>
	<vertfile path="projects/Tutorial_3/render.vert" />
	<fragfile path="projects/Tutorial_3/render.frag"/>
</render>
```


