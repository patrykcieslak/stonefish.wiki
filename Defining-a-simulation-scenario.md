### Ways to define a simulation scenario
The simulation scenario can be defined in two ways: by writing lines of code or by using a scenario description file parser (XML parser). Both ways can also be combined, by first loading the scenario from a file and then modifying it using code. This gives access to the full functionality of the library, allows for non-standard definitions, as well as opens the possibility of using extensions developed for the library. In all cases, the definitions have to be placed inside the `void BuildScenario()` method of your subclass of `class SimulationManager`.

The **SI unit system** is used for the definitions and computations throughout the simulation library.\
The **NED coordinate system** (North-East-Down) is used as the global reference frame. 

### Using the scenario description file parser
Loading the scenario from a file, by using the parser, can be achieved through the following lines of code:
```
sf::ScenarioParser parser(this);
parser.Parse("scenario_file_path.scn");
```
To learn about the syntax and contents of a properly defined description file go [here](https://github.com/patrykcieslak/stonefish/wiki/Using-scenario-description-files).

### Defining simulation scenario in code
The simulation scenario is composed of definitions of (the following order should be used during implementation):
1. [Physical and graphical materials](https://github.com/patrykcieslak/stonefish/wiki/Defining-a-simulation-scenario#defining-materials)
2. [Environment type](https://github.com/patrykcieslak/stonefish/wiki/Defining-a-simulation-scenario#defining-the-environment-type-medium) (ocean, ground)
3. [Environment geometry](https://github.com/patrykcieslak/stonefish/wiki/Defining-a-simulation-scenario#building-the-environment) (static and dynamic)
4. [Robots](https://github.com/patrykcieslak/stonefish/wiki/Defining-a-simulation-scenario#building-a-robot):
    - Links
    - Joints
    - Sensors
    - Actuators

### Defining materials
There are two kinds of materials that can be defined: physical and graphical. Physical materials define properties of bodies such as density and restitution and thus allow for automatic calculation of mass and inertia, based on geometry. There is also a mechanism to define friction character between bodies, by setting static and dynamic friction coefficients between all possible material pairs. On the other hand, graphical materials define how the objects are rendered, thus they only exist in graphical mode simulations. All materials are rendered with a Cook-Torrance model, parametrised by reflectance, roughness, metallicity and reflection factor (0.0 = no reflections, 1.0 = mirror). Additionally, it is possible to attach a texture to a material, which will be used as reflectance (multiplied by the reflectance colour). It should be noticed that physical and graphical materials are not connected, i.e., an arbitrary pair can be applied to each body.

Use the following code to define physical materials:
```
CreateMaterial("Aluminium", sf::Scalar(2791), sf::Scalar(0.7));
CreateMaterial("Steel", sf::Scalar(7891), sf::Scalar(0.9));
```

The above definition of materials requires the following definition of friction interaction:
```
SetMaterialsInteraction("Aluminium", "Aluminium", sf::Scalar(0.7), sf::Scalar(0.4));
SetMaterialsInteraction("Steel", "Steel", sf::Scalar(0.4), sf::Scalar(0.1));
SetMaterialsInteraction("Aluminium", "Steel", sf::Scalar(0.8), sf::Scalar(0.5));
```

Use the following code to define a graphical material:

`CreateLook("red", sf::Color::RGB(1.f,0.f,0.f), 0.1f, 0.0f, 0.f, "texture.png");`

### Defining the environment type (medium)
_Stonefish_ library is prepared to be used as a general robot simulator, which implements crucial elements for marine robotics. The standard simulation medium is air, which can be used for the ground and flying robots (copters). If the user is interested in simulating marine robots, a virtual ocean has to be enabled using a method `void EnableOcean(sf::Scalar waves, sf::Fluid f)`, where the first argument defines if geometrical waves should be simulated and what is the ocean state, while the second argument is the definition of liquid filling the ocean. If no arguments are passed to the method, an ocean filled with water, without physical waves, is enabled. Moreover, there is an option of defining different fluid velocity fields in the ocean (currents) as well as in the atmosphere (wind). As an example, a jet velocity field in the ocean is defined as follows:
```
sf::Jet* jet = new sf::Jet(sf::Vector3(0.0,1.0,1.0), sf::Vector3(1.0,0.0,0.0), sf::Scalar(0.1), sf::Scalar(1.0));
getOcean()->AddVelocityField(jet);
```
The type of physics simulation does not only depend on the environment itself but also on the choice made for every dynamic body. While creating these bodies, as standalone or as links of a robot, a flag of type `sf::BodyPhysicsType` has to be set. The following options are possible, with their corresponding meaning:

- `SURFACE_BODY` - no aerodynamic or hydrodynamic forces computed
- `FLOATING_BODY` - buoyancy and hydrodynamic drag is computed, no added mass effect
- `SUBMERGED_BODY` - buoyancy and hydrodynamic forces including added mass effect are computed
- `AERODYNAMIC_BODY` - aerodynamic drag is computed (lift not supported for general bodies)

Apart from the physics simulation, the environment setup also concerns the rendering part, which is important for realistic simulation of virtual cameras. In case of the ocean, method `getOcean()->SetupWaterProperties(...)` can be used to define the type of water simulated and its turbidity. While for the atmosphere, method `getAtmosphere()->SetupSunPosition(...)` lets the user setup the position of the Sun in the sky, by providing direct azimuth/elevation data or geographical coordinates with time.

### Building the environment
The environment can be built of static and dynamic objects. Static objects are fixed to the global frame. They should be used whenever possible as they are much less computationally expensive in terms of collisions. Moreover, only in case of static objects concave collision geometry is supported directly. Dynamic objects are rigid bodies which are not fixed to any frame, i.e., they can freely move and be moved. Their collision geometry is always approximated with a convex hull. However, using the `class Compound` allows for creating a rigid body which is a combination of other rigid bodies and thus a concave sum of meshes can be actually created. All about creating dynamic bodies can be found [here](https://github.com/patrykcieslak/stonefish/wiki/Dynamic-bodies).

The following code is an example of defining an environment and adding it to the simulation scenario. The example assumes that a physical material called "Rock" and a graphical look called "seabed" were defined.
```
sf::Plane* plane = new sf::Plane("Bottom", sf::Scalar(10000.0), "Rock", "seabed");
AddStaticEntity(plane, sf::Transform(sf::IQ(), sf::Vector3(0.0,0.0,5.0)));
sf::Obstacle* box = new sf::Obstacle("Box", sf::Vector3(1.0,1.0,1.0), "Rock", "seabed");
AddStaticEntity(box, sf::Transform(sf::IQ(), sf::Vector3(0.0,0.0,4.5)));
sf::Cylinder* cylinder = new sf::Cylinder("Cylinder", sf::Scalar(0.5), sf::Scalar(2.0), sf::Transform::getIdentity(), "Rock", sf::BodyPhysicsType::SUBMERGED_BODY, "seabed");
AddSolidEntity(cylinder, sf::Transform(sf::IQ(), sf::Vector3(0.0,0.0,2.0)));
```

### Building a robot
The following steps have to be completed in order to build a robot using the _Stonefish_ library:
1. Defining links
2. Defining sensors
3. Defining actuators
4. Building the structure
5. Attaching sensors and actuators
6. Adding robot to the simulation scenario

An example code is attached below, which presents how a simple robot can be built. In the code it is assumed that a physical material called "Steel" and a graphical look called "green" were defined.
```
//Defining links
sf::Sphere* base = new sf::Sphere("Base", sf::Scalar(0.2), sf::I4(), "Steel", sf::BodyPhysicsType::SURFACE_BODY, "green");
sf::Box* link1 = new sf::Box("Link1", sf::Vector3(0.1,0.02,0.5), sf::Transform(sf::Quaternion(M_PI_2,0,0), sf::Vector3(0.0,0.0,-0.2)), "Steel", sf::BodyPhysicsType::SURFACE_BODY, "green");
sf::Box* link2 = new sf::Box("Link2", sf::Vector3(0.1,0.02,0.5), sf::Transform(sf::Quaternion(M_PI_2,0,0), sf::Vector3(0.0,0.0,-0.2)), "Steel", sf::BodyPhysicsType::SURFACE_BODY, "green");

std::vector<sf::SolidEntity*> links;
links.push_back(link1);
links.push_back(link2);

//Defining sensors
sf::IMU* imu = new sf::IMU("IMU", sf::Scalar(-1), 1000);
sf::RotaryEncoder* enc = new sf::RotaryEncoder("Encoder", sf::Scalar(-1), 1000);
 
//Defining actuators
sf::ServoMotor* srv = new sf::ServoMotor("Servo", sf::Scalar(1.0), sf::Scalar(1.0), sf::Scalar(10.0));
 
//Building the structure
sf::Robot* robot = new sf::Robot("Robot", false);
robot->DefineLinks(base, links);
robot->DefineRevoluteJoint("Joint1", "Base", "Link1", sf::Transform(sf::IQ(), sf::Vector3(0.0,0.25,-0.2)), sf::Vector3(0.0,1.0,0.0), std::make_pair(1.0, -1.0));
robot->DefineRevoluteJoint("Joint2", "Base", "Link2", sf::Transform(sf::IQ(), sf::Vector3(0.0,-0.25,-0.2)), sf::Vector3(0.0,1.0,0.0), std::make_pair(1.0, -1.0));

//Attaching sensors and actuators   
robot->AddLinkSensor(imu, "Link2", sf::I4());
robot->AddJointSensor(enc, "Joint2");
robot->AddJointActuator(srv, "Joint1");
    
//Adding robot to the simulation scenario
AddRobot(robot, sf::Transform(sf::IQ(), sf::Vector3(0.0,0.0,-2.0)));
```