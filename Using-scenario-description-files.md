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

A static body is defined using `<static name="body_name" type="body_type"> ... </static>`. The name of the body should be unique in the simulation scenario. The body type has to be equal to one of the types specified below and it determines how the body will be created, i.e., what tags will have to be included in the description.
Some of the tags are common for all types of bodies like their location and orientation in the world (NED) frame which is fixed for a static body by definition.

1. Plane `type="plane"`

An infinite plane.
```
<static name="plane_name" type="plane">
    <material name="material_name"/>
    <look name="look_name"/>
    <world_transform rpy="roll pitch yaw" xyz="x y z"/>
</static>
```

2. Sphere `type="sphere"`

A sphere (ball) with a specified radius.
```
<static name="sphere_name" type"sphere">
    <dimensions radius="radius"/>
    <material name="material_name"/>
    <look name="look_name"/>
    <world_transform rpy="roll pitch yaw" xyz="x y z"/>
</static>
```

3. Cylinder `type="cylinder"` 

A cylinder with a specified radius and height, with its axis aligned with the local Z axis. 
```
<static name="cylinder_name" type"cylinder">
    <dimensions radius="radius" height="height"/>
    <material name="material_name"/>
    <look name="look_name"/>
    <world_transform rpy="roll pitch yaw" xyz="x y z"/>
</static>
```

4. Box `type="box"`

A box with specified width, height and length.
```
<static name="box_name" type="box">
    <dimensions xyz="width length height"/>
    <material name="material_name"/>
    <look name="look_name"/>
    <world_transform rpy="roll pitch yaw" xyz="x y z"/>
</static>
```

5. Mesh `type="model"`

An arbitrary mesh made of triangles. The geometry can be specified separately for the physics computation and the rendering. If only physical geometry is specified it is also used for rendering. The geometry can be loaded from STL or OBJ files (ASCII format).
```
<static name="mesh_name" type="model">
    <physical>
        <mesh filename="path_to_mesh_file1" scale="geometry_scaling"/>
        <origin rpy="roll pitch yaw" xyz="x y z"/> 
    </physical>
    <visual> <!-- optional -->
        <mesh filename="path_to_mesh_file2" scale="geometry_scaling"/>
        <origin rpy="roll pitch yaw" xyz="x y z"/>
    </visual>
    <material name="material_name"/>
    <look name="look_name"/>
    <world_transform rpy="roll pitch yaw" xyz="x y z"/>
</static>
```

6. Terrain `type="terrain"`

A heightfield terrain built based on a bitmap.
```
<static name="box_name" type="box">
    <height_map filename="path_to_height_map"/>
    <dimensions scalex="meters_per_px_in_x" scaley="meters_per_px_in_y" height="maximum_height"/>
    <material name="material_name"/>
    <look name="look_name"/>
    <world_transform rpy="roll pitch yaw" xyz="x y z"/>
</static>
```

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