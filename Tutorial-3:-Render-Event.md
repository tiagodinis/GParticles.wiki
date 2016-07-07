This tutorial will cover how we can draw our particles in different ways with the render event.

As always, we make a copy of the previous [tutorial](https://github.com/tiagoddinis/GParticles/wiki/Tutorial-2:-Emission-and-Update) folder, changing every name reference to "_Tutorial_3_". Opening "_Tutorial_3.xml_", we expand the [render](https://github.com/tiagoddinis/GParticles/wiki/render-tag) tag, remove its [prefab attribute](https://github.com/tiagoddinis/GParticles/wiki/The-prefab-attribute) and add our file tags. Here, however, GParticles requires we use specific tags for the file type we are referencing, instead of simply using [file](https://github.com/tiagoddinis/GParticles/wiki/file-tag) like before. We'll keep writing small functions most of the time, but, on the render event, these functions will belong to a vertex, geometry or fragment shader, having an impact on certain aspects, such as variable names. If you have no idea what shaders are and how they are used in the OpenGL pipeline, consider checking one of the following resources before continuing this tutorial:
* [lighthouse3D - OpenGL pipeline and shader tutorials](http://www.lighthouse3d.com/tutorials/glsl-tutorial/)
* [Learn OpenGL - Getting Started tutorials](http://learnopengl.com/#!Getting-started/Hello-Triangle)

Aight. Since we'll need a vertex and fragment shader, we add the [vertfile](https://github.com/tiagoddinis/GParticles/wiki/vertfile-tag) and [fragfile](https://github.com/tiagoddinis/GParticles/wiki/fragfile-tag) tags.

```xml
<render>
    <vertfile path="projects/Tutorial_3/point.vert" />
    <fragfile path="projects/Tutorial_3/color.frag"/>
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

-----------------------------------------------------------------------------------
// point.frag
out vec4 fragColor;

void main()
{
    fragColor = @colorsV;
}
```

![](http://i.imgur.com/JTgrsMX.gif)

So far, we just defined the functionality hidden by the [prefab attribute](https://github.com/tiagoddinis/GParticles/wiki/The-prefab-attribute), so there's nothing particularly amazing going on if we run the project. And so, it is time for another tag to make its debut.

The [rendertype](https://github.com/tiagoddinis/GParticles/wiki/rendertype-tag) tag indicates the particle system render type, impacting how its particles are represented on screen. The render type can be "point", "billboard" and "model", defaulting to "point" if it is not explicitly defined. Also, the "billboard" and "model" render types require an asset, an image and a 3D primitive, respectively, that is referenced by a file path.

We'll start with the "model" render type and draw our particles as spheres.

```xml
<render>
    <rendertype type="model" path="assets/models/sphere/sphere.obj"/>

    <vertfile path="projects/Tutorial_3/model.vert" />
    <fragfile path="projects/Tutorial_3/color.frag" />
</render>
```

Because we are using this render type, after [the header generation](https://github.com/tiagoddinis/GParticles/wiki/Header-Generation) process, our shader gains access to 3 new resources relative to every model vertex: vertexPosition, vertexNormal and texCoord. The names are pretty self-explanatory. If we want to draw a model for every instance of a particle we'll need to take into account every model vertex vertexPosition and offset it with the particle's own position, like so:

```c++
void main()
{
    @colorsV = @colors;
    vec4 surfacePointPos = vec4(vertexPosition,1) + @positions;
    gl_Position = projection * view * model * surfacePointPos;
}
```

Let's also change the maxParticles uniform override to 2, so we can see what's going on and have two nice balls moving around :smile:

```xml
<override type="uniform" name="maxParticles" value=2 />
```
![](http://i.imgur.com/i7lcvSN.gif)

What a sight.

Now let's try the billboard render type. Billboards are 2D elements incrusted in a 3D world and one of the most common ways to render particles in applications, since a large amount of them can be drawn in real time with any modern GPU, as they are nothing but simple polygons (usually quads) capable of transparency. 
In GParticles, we use the particle position information to create our billboard quad, with the help of a [geometry shader](https://www.opengl.org/wiki/Geometry_Shader), able to process and generate 3D primitives. In "_Tutorial_3.xml_" we use the following setup:

```xml
...

<override type="uniform" name="maxParticles" value=500 />

...

<render>
    <rendertype type="billboard" path="assets/images/snow.png" />

    <vertfile path="projects/Tutorial_3/billboard.vert" />
    <geomfile path="modules/utilities.glsl" />
    <geomfile path="modules/billboard.glsl" />
    <geomfile path="projects/Tutorial_3/billboard.geom" />
    <geomfile path="templates/billboardMain.glsl" />
    <fragfile path="projects/Tutorial_3/billboardColor.frag" />
</render>
```

As you can see, we are using two modules ("_billboard.glsl_" has "_utilities.glsl_" dependencies) and a billboard template. This template is very specific to billboard generation, receiving as input an array with four vec4 elements, from a user defined `transform` function. Each array element holds the camera space position coordinates of a billboard quad vertex. The template code then projects those quad coordinates into screen space and finally assembles our new primitive. This requires that vertfile only transforms particle positions to camera space. So, we define the "_billboard.vert_" file as:

```c++
void main()
{
    @colorsV = @colors;
    gl_Position = view * model * @positions;
}
```

We'll draw our billboards as they usually appear in 3D applications, facing the camera at all times. To do so, we define the previously mentioned `transform` function, calling the "_billboard.glsl_" module `getQuad` function. Particle color data is passed through so that it reaches the fragment shader.

```c++
vec4[4] transform()
{
    @colorsG = @colorsV[0];

    return  getQuad(0.3, 0.3);
}
```

We could easily change modify our quads with the "_billboard.glsl_" module we included. It provides us with plenty of functions that manipulate billboards (for example, changing their orientation or stretching them taking into account their velocity vector).

It should also be noted that geometry shaders in GParticles are not limited to this small use case; you can use them as you wish, create your own templates and wacky effects.

All that is left for us to do is changing the fragfile so that it maps the image we indicated with the billboard vertices. We'll also change the final image color.

```c++
uniform sampler2D particleTexture;

out vec4 fragColor;

void main()
{
    fragColor = texture(particleTexture, @texCoordsG);
    fragColor.xyz = @colorsG.xyz;
}
```

![](http://i.imgur.com/TeHlUDz.gif)

Et voilàt, a billboard particle system. If you've been keeping up to this point, congratulations! With a bit of creativity, you are now able to design a lot of different particle systems. It ain't all over though, see the next [tutorial](https://github.com/tiagoddinis/GParticles/wiki/Tutorial-4:-Collisions) to learn how you can make particles interact with the world!

---
**Exercises:**

* Starting from our model render type example, create a particle system where both spheres move in circles around the origin, changing colors after a full circle. Also, try to improve the particle looks by implementing the [Phong shading](https://en.wikipedia.org/wiki/Phong_shading) model.
* Find a way to make the billboard particle system rotate around itself. Experiment with the "_billboard.glsl_" functions and see if you can make them look better in regards to the particle system movement.
* How about choosing one particle to have a different color and propagate that color to other particles in close proximity?