### Scenario description files

For the convenience of the users, the _Stonefish_ library implements a parser class, for loading simulation scenarios from specially formulated scenario description files (SCN). These are XML files, with a syntax similar to the _URDF_. Due to the unique features of the simulation library, some of the tags used in the SCN files are specific to it and different from other formats. Every SCN file has to contain a root node called `<scenario>`, i.e., all definitions have to be written between the tags `<scenario> ... </scenario>`. It is possible to include one file in another to allow for the reuse of common definitions. The includes can only be used at the root level, by writing `<include file="path_to_file"/>`. All paths defined in the SCN files are automatically recognised as absolute, if they begin with `/` or `~`, or as relative to the data directory passed to the constructor of the `class SimulationApp` otherwise.    

### Obligatory definitions

Every description of a simulation scenario has to contain the following elements:
1. Environment definition
```
<environment>
    <ned latitude="40.0" longitude="3.0"/> <!-- geographic coordinates of the NED origin -->
    <sun azimuth="20.0" elevation="50.0"/> <!-- sun position -->
    <ocean enabled="true" waves="0.0"/> <!-- ocean simulation settings -->
</environment>
```
2. Physical materials definitions
```
<materials>
    <material name="Fiberglass" density="1500.0" restitution="0.3"/> <!-- definition of a material -->
    <material name="Aluminium" density="2710.0" restitution="0.7"/>
    <friction_table> <!-- definition of friction coefficients between all material pairs -->
	<friction material1="Fiberglass" material2="Fiberglass" static="0.5" dynamic="0.2"/>
	<friction material1="Fiberglass" material2="Aluminium" static="0.3" dynamic="0.05"/>
	<friction material1="Aluminium" material2="Aluminium" static="0.8" dynamic="0.5"/>
    </friction_table>
</materials>
```
3. Graphical materials definitions
```
<looks>
    <look name="yellow" rgb="1.0 0.9 0.0" roughness="0.3"/>
    <look name="gray" gray="0.3" roughness="0.4" metalness="0.5"/>
    <look name="textured" gray="1.0" roughness="0.3" texture="tex.png"/>
</looks>
```
When the obligatory elements are defined, the description should be filled with definitions of static bodies, dynamic bodies and robots, to be simulated in the environment. When defining these elements, the names of the created materials and looks have to be used (case sensitive).

### Defining static bodies
Elements of the environment, like terrain, structures, fixed obstacles, can be considered static bodies and should be defined as such, to improve performance of the simulation. Apart from the efficiency side, the geometry used for the static bodies can be arbitrary, i.e., does not have to be convex to achieve correct collisions.

### Defining dynamic bodies
All bodies that should move and do not constitute a multi-body system have to be defined as dynamic bodies. For these type of bodies a convex hull is built for collision computation. Therefore, to achieve correct collisions for a non-convex body, it is necessary to compose a it from multiple convex bodies, using the _compound_ body type.

### Defining robots
All multi-body systems, with rigid-bodies connected by joints, are considered robots. This does not necessary mean actual robots but for example a panel with rotating valves. Robots are built from links, joints, sensors and actuators.

#### Links

#### Joints

#### Sensors

#### Actuators

### Example of a simulation scenario
....