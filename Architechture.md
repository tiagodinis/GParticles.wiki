GParticles is composed by 3 main components: the project loader, the systems singleton, and the data singleton.

![Imgur](http://i.imgur.com/dZeHmsW.png)

GP_Data is the class responsible for [resource](https://github.com/tiagoddinis/GParticles/wiki/GParticles-Resources) management. It has a singleton, that can be referenced using the `GPDATA` definition through which is possible acessing, updating and adding new resources ([buffers](https://github.com/tiagoddinis/GParticles/wiki/GParticles-Resources#buffers), [atomics](https://github.com/tiagoddinis/GParticles/wiki/GParticles-Resources#atomics) and [uniforms](https://github.com/tiagoddinis/GParticles/wiki/GParticles-Resources#uniforms)). It also provides some other useful data, such as the viewport dimensions or the current time in various time units.

![Imgur](http://i.imgur.com/HyqUiQ2.png)

GP_Systems has a singleton (referenced using `GPARTICLES`) that holds the previously loaded particle systems. It allows some operations on those particle systems, such as the pausing/resuming of their execution. 

Image

The particle system itself contains only data 


The project loader simply loads an xml file with the particle systems configurations, processes that information and fills the two singletons with data.


