### Scenario description files

For the convenience of the users, the _Stonefish_ library implements a parser class, for loading simulation scenarios from specially formulated scenario description files (SCN). These are XML files, with a syntax similar to the _URDF_. Due to the unique features of the simulation library, some of the tags used in the SCN files are specific to it and different from other formats. Every SCN file has to contain a root node called `<scenario>`, i.e., all definitions have to be written between the tags `<scenario> ... </scenario>`. It is possible to include one file in another to allow for the reuse of common definitions. The includes can only be used at the root level, by writing `<include file="path_to_file"/>`. All paths defined in the SCN files are automatically recognised as absolute, if they begin with `/` or `~`, or as relative to the data directory passed to the constructor of the `class SimulationApp` otherwise. Whenever an attribute requires passing multiple values, these values have to be separated by spaces, e.g., `<world_transform rpy="0.0 3.1415 0.0" xyz="1.0 2.0 3.0"/>`.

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
When the obligatory elements are defined, the description should be filled with definitions of [static bodies](https://github.com/patrykcieslak/stonefish/wiki/Using-scenario-description-files#static-bodies), [dynamic bodies](https://github.com/patrykcieslak/stonefish/wiki/Using-scenario-description-files#dynamic-bodies) and [robots](https://github.com/patrykcieslak/stonefish/wiki/Using-scenario-description-files#robots), to be simulated in the environment. When defining these elements, the names of the created materials and looks have to be used (case sensitive).

### Static bodies
Elements of the environment, like terrain, structures, fixed obstacles, can be considered static bodies and should be defined as such, to improve performance of the simulation. Apart from the efficiency side, the geometry used for the static bodies can be arbitrary, i.e., does not have to be convex to achieve correct collisions.

A static body is defined using `<static name="[1]" type="[2]">[3]</static>`. The name of the body [1] should be unique across the simulation scenario. The body type [2] has to be equal to one of the types specified below and it determines how the body will be created, i.e., which tags will have to be included in the description [3].
Some of the tags are common for all types of bodies like the material the body is made of [4], its look determining the rendering style [5] and its orientation [6] and position [7] in the world (NED) frame, which is fixed for a static body by definition. Therefore, a general structure of the definition of a static body is the following:
```
<static name="[1]" type="[2]">
    [definitions specific for a selected body type]
    <material name="[4]"/>
    <look name="[5]"/>
    <world_transform rpy="[6]" xyz="[7]"/>
</static>
```
Tags specific for each available body type are the following:

1. Plane `type="plane"` - an infinite plane: no additional tags.

2. Sphere `type="sphere"` - a sphere (ball) with a specified radius:  
`<dimensions radius="1.0"/>`

3. Cylinder `type="cylinder"` - a cylinder with a specified radius and height, with its axis aligned with the local Z axis:  
`<dimensions radius="1.0" height="2.0"/>`

4. Box `type="box"` - a box with specified width, height and length:  
`<dimensions xyz="0.5 1.0 2.0"/>`
   
5. Mesh `type="model"` - an arbitrary mesh made of triangles. The geometry can be specified separately for the physics computation and the rendering. If only physical geometry is specified it is also used for rendering. The geometry can be loaded from STL or OBJ files (ASCII format). The origin tag is used to apply local transformation to the geometry, i.e., transformation in the frame defined by the 3D software used to save the geometry.
```
<physical>
    <mesh filename="statue_phy.obj" scale="1.0"/>
    <origin rpy="0.0 0.0 0.0" xyz="0.0 0.0 0.0"/> 
</physical>
<visual> <!-- optional -->
    <mesh filename="statue_gra.obj" scale="1.0"/>
    <origin rpy="0.0 0.0 0.0" xyz="0.0 0.0 0.0"/>
</visual>
```

6. Terrain `type="terrain"` - a heightfield terrain built based on a bitmap. Scale of the terrain is defined in meters per pixel.
```
<height_map filename="terrain.png"/>
<dimensions scalex="0.1" scaley="0.1" height="10.0"/>
```

_Following the above instructions, an exemplary static cylinder can be defined as:_
```
<static name="Cylinder1" type="cylinder">   
    <dimensions radius="1.0" height="2.0"/>
    <material name="Aluminium"/>
    <look name="yellow"/>
    <world_transform rpy="0.0 0.0 0.0" xyz="0.0 0.0 2.0"/>
</static>
```

### Dynamic bodies
All bodies that should move and do not constitute a multi-body system have to be defined as [dynamic bodies](https://github.com/patrykcieslak/stonefish/wiki/Dynamic-bodies). For these type of bodies a convex hull is built for collision computation. Therefore, to achieve correct collisions for a non-convex body, it is necessary to compose a it from multiple convex bodies, using the [compound body](https://github.com/patrykcieslak/stonefish/wiki/Using-scenario-description-files#compound-bodies) type. Whenever possible, one of the basic solid shapes should be used to improve collision detection performance and enable analytical computation of collision points, i.e., achieve smooth collision with curved surfaces.

A dynamic body is defined using `<dynamic name="[1]" type="[2]" physics="[3]" buoyant="[4]">[5]</dynamic>`. The name of the body [1] should be unique across the simulation scenario. The body type [2] has to be equal to one of the types specified below and it determines how the body will be created, i.e., which tags will have to be included in the description [5]. Moreover, the type of physics computations [3] as well as a boolean flag determining if the body is buoyant [4] have to be defined, to ensure proper behaviour of the body. Some of the tags in the body description [5] are common for all types of bodies, like the material the body is made of [6], its look determining the rendering style [7] and its initial orientation [8] and position [9] in the world (NED) frame. Therefore, a general structure of the definition of a dynamic body is the following:
```
<dynamic name="[1]" type="[2]" physics="[3]" buoyant="[4]">
    [definitions specific for a selected body type]
    <material name="[6]"/>
    <look name="[7]"/>
    <world_transform rpy="[8]" xyz="[9]"/>
</dynamic>
```
Tags specific for each available body type are the following:

1. Sphere `type="sphere"` - a sphere (ball) with a specified radius:
```
<dimensions radius="1.0"/>    
<origin rpy="0.0 0.0 0.0" xyz="0.0 0.0 0.0"/>
```

2. Cylinder `type="cylinder"` - a cylinder with a specified radius and height, with its axis aligned with the local Z axis:  
```
<dimensions radius="1.0" height="2.0"/>
<origin rpy="0.0 0.0 0.0" xyz="0.0 0.0 0.0"/>
```

3. Box `type="box"` - a box with specified width, height and length:  
```
<dimensions xyz="0.5 1.0 2.0"/>
<origin rpy="0.0 0.0 0.0" xyz="0.0 0.0 0.0"/>
```

4. Torus `type="torus"` - a torus with a specified major and minor radius:
```
<dimensions major_radius="1.0" minor_radius="0.1"/>
<origin rpy="0.0 0.0 0.0" xyz="0.0 0.0 0.0"/>
```

5. Mesh `type="model"` - an arbitrary mesh made of triangles. The geometry can be specified separately for the physics computation and the rendering. If only physical geometry is specified it is also used for rendering. The geometry can be loaded from STL or OBJ files (ASCII format). The origin tag is used to apply local transformation to the geometry, i.e., transformation in the frame defined by the 3D software used to save the geometry.
```
<physical>
    <mesh filename="pipe_phy.obj" scale="1.0"/>
    <origin rpy="0.0 0.0 0.0" xyz="0.0 0.0 0.0"/> 
</physical>
<visual> <!-- optional -->
    <mesh filename="pipe_gra.obj" scale="1.0"/>
    <origin rpy="0.0 0.0 0.0" xyz="0.0 0.0 0.0"/>
</visual>
```

_Following the above instructions, an exemplary dynamic torus can be defined as:_
```
<dynamic name="Torus1" type="torus" physics="submerged" buoyant="true">   
    <dimensions major_radius="1.0" minor_radius="0.2"/>
    <origin rpy="0.0 0.0 0.0" xyz="0.0 0.0 0.0"/>
    <material name="Aluminium"/>
    <look name="yellow"/>
    <world_transform rpy="0.0 0.0 0.0" xyz="0.0 0.0 2.0"/>
</dynamic>
```

#### Compound bodies
A special type of body, called _compound_, can be created, to allow for intuitive construction of a group of rigidly connected elements and/or enable correct collision with non-convex geometry. A compound body is composed of external and internal parts, with at least one obligatory external part. The general structure of a compound body definition is following:
```
<dynamic name="[1]" type="[2]" physics="[3]" buoyant="[4]">
    <external_part name="[1.1]" type="[1.2]" physics="[1.3]" buoyant="[1.4]">
        [definitions specific for the type of part selected]
        <material name="[1.5]"/>
        <look name="[1.6]"/>
        <compound_transform rpy="[1.7]" xyz="[1.8]"/>
    </external_part>
    ...
    <internal_part name="[2.1]" type="[2.2]" physics="[2.3]" buoyant="[2.4]">
        [definitions specific for the type of part selected]
        <material name="[2.5]"/>
        <look name="[2.6]"/>
        <compound_transform rpy="[2.7]" xyz="[2.8]"/>
    <internal_part/>
    <world_transform rpy="[5]" xyz="[6]"/>
</dynamic>
```
It can be noticed that the definition of each compound body part, internal or external, is the same as the definition of a single dynamic body, i.e., each part can be one of the five types of dynamic bodies defined above. There are two differences though: instead of the _world transform_ we have a _compound transform_ [1.7-1.8, 2.7-2.8], which positions the part in the origin frame of the compound body, and the physics computed for the parts change depending if they are defined as internal or external, e.g., fluid damping forces do not act on internal parts. The _world transform_ of the whole body is defined outside the definition of the parts [5-6]. There is no definition of material or look for the whole body because these properties can change for each part.

### Robots
All multi-body systems, with rigid-bodies connected by joints, are considered robots. This does not necessary mean actual robots but for example a panel with rotating valves. Robots are built from links, joints, sensors and actuators.

#### Links

#### Joints

#### Sensors

#### Actuators

### Example of a simulation scenario
....