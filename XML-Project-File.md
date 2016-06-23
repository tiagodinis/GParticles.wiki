To use GParticles, you need to provide an xml file that holds the configurations of the desired effects. The xml file must have the following tag structure:

<ul>
  <li><a href="https://github.com/tiagoddinis/ParticleSystem/wiki/project-tag">project</a></li>
  <ul>
    <li><a href="#resources">resources</a></li>
    <ul>
      <li><a href="#private">private</a></li>
      <ul>
        <li><a href="#buffer">buffer</a></li>
        <li><a href="#atomic">atomic</a></li>
        <li><a href="#uniform">uniform</a></li>
      </ul>
      <li><a href="#global">global</a></li>
      <ul>
        <li><a href="#buffer">buffer</a></li>
        <li><a href="#atomic">atomic</a></li>
        <li><a href="#uniform">uniform</a></li>
      </ul>
    </ul>
    <li><a href="#psystem">psystem</a></li>
    <ul>
      <li><a href="#properties">properties</a></li>
      <ul>
        <li><a href="#position">position</a></li>
        <li><a href="#rotation">rotation</a></li>
        <li><a href="#scale">scale</a></li>
        <li><a href="#lifetime">lifetime</a></li>
        <li><a href="#numWorkGroups">numWorkGroups</a></li>
      </ul>
      <li><a href="#">events</a></li>
      <ul>
        <li><a href="#">emitter</a></li>
        <li><a href="#">updater</a></li>
        <li><a href="#">collision</a></li>
        <li><a href="#">render</a></li>
      </ul>
    </ul>
  </ul>
</ul> 

## Tags
### <a name="#project">project</a>
The outer tag of the xml file. Works only as a first handle for the GParticles Loader.

Child tags: [resources](#resources), [psystem](#psystem)

### <a name="#resources">resources</a>
The outer tag of the resources to load.

| attribute | type | description
|-----------|------|-------------
| prefab | string | [the prefab attribute](#prefab)

Child tags: [private](#private), [global](#global)

### <a name="#private">private</a>
Tag that holds every private resource. To learn more about the difference between private and global resources check this.

Child tags: [buffer](#buffer), [atomic](#atomic), [uniform](#uniform)

### <a name="#global">global</a>
Tag that holds every global resource. To learn more about the difference between private and global resources check this.

Child tags: [buffer](#buffer), [atomic](#atomic), [uniform](#uniform)

### <a name="#buffer">buffer</a>
Tag that holds the definition of a buffer to load. A buffer is a 1 dimensional container of a given number of elements and type.

| attribute | type | description
|-----------|------|-------------
| name      | string | the string that identifies the buffer
| type      | string | buffer element type (float, vec2 or vec4 )
| elements  | uint | number of elements of the indicated type

_Example:_ `<buffer name="lifetimes" elements=512 type="float"/>`


### <a name="#atomic">atomic</a>
Tag that holds the definition of an atomic to load. Atomics are unsigned int hardware counters that can only be incremented, decremented and have its value read. They can also be set in CPU with a given value;

| attribute | type | description
|-----------|------|-------------
| name      | string | the string that identifies the atomic
| value | uint | atomic initial value

_Example:_ `<atomic name="aliveParticles" value=0 />`


### <a name="#uniform">uniform</a>
Tag that holds the definition of an unifom to load. Uniforms work as global variables on the programs that process  particle data, and do not change during the execution of one of such programs.

| attribute | type | description
|-----------|------|-------------
| name      | string | the string that identifies the uniform
| type      | string | uniform type (float, vec2 or vec4 )
| value | float | uniform float value
| x | float | vector uniform x value
| y | float | vector uniform y value
| z | float | vector uniform z value
| w | float | vector uniform w value

_Example 1:_ `<uniform name="maxParticles" type="float" value=10 />`

_Example 2:_ `<uniform name="ligthDirection" type="vec4" x=0.3 y=0.1 z=0.3 w=0/>`



### <a name="#psystem">psystem</a>
Tag that holds all the relevant information of a single particle system.

| attribute | type | description
|-----------|------|-------------
| name      | string | the string that identifies the particle system
| prefab | string | [the prefab attribute](#prefab)

Child tags: [properties](#properties), [events](#events)



### <a name="#properties">properties</a>
Tag that holds all the psystem properties. A property is a general piece of information relative to the particle system as a whole.

| attribute | type | description
|-----------|------|-------------
| prefab | string | [the prefab attribute](#prefab)

Child tags: 
[position](#position), [rotation](#rotation), [scale](#scale), [lifetime](#lifetime), [numWorkGroups](#numWorkGroups)



### <a name="#position">position</a>
Tag that contains the world space position of the corresponding particle system.

| attribute | type | description
|-----------|------|-------------
| x | float | particle system's x coordinate
| y | float | particle system's y coordinate
| z | float | particle system's z coordinate



### <a name="#rotation">rotation</a>
Tag that contains the rotation of the corresponding particle system. The rotation is indicated in degrees about a selected arbitrary axis.

| attribute | type | description
|-----------|------|-------------
| x | float | axis x component
| y | float | axis y component
| z | float | axis z component
| angle | float | rotation angle in degrees



### <a name="#scale">scale</a>
Tag that contains the scale of the corresponding particle system.

| attribute | type | description
|-----------|------|-------------
| x | float | x axis scale
| y | float | y axis scale
| z | float | z axis scale



### <a name="#lifetime">lifetime</a>
Tag that contains the lifetime of the corresponding particle system.

Default behaviour is

| attribute | type | description
|-----------|------|-------------
| x | float | x axis scale



### <a name="#numWorkGroups">numWorkGroups</a>



### <a name="#maxparticles">The maxParticles uniform</a>



### <a name="#prefab">The prefab attribute</a>

### <a name="#pvsg">Private vs Global Resources</a>
Example:

```xml
<project>
  <resources>
    ...
  </resources>

  <psystem>
    ...
  </psystem>
</project>
```

### END WITH A TABLE WITH ALL THE RELEVANT INFORMATION

***

To load the project, create a GPManager object and fill it with the parsed data from the GPLoader, like so:
```c++
GPManager gpManager;
GPLoader::loadProject(<xmlFilePath>, gpManager);
```
<a name="ccc"></a>
To update and render the indicated particle systems, call gpManager's processParticles method on your main application loop, passing in the required parameters:
```c++
while(!exit()) {
    ...
    gpManager.processParticles(c.getViewMatrix());
    ...
}
```