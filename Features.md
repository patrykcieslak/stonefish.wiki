### Physics

The _Stonefish_ library uses the _Bullet Physics_ library at its core, to deliver high quality, realtime physics simulation. It combines three elements: the rigid body dynamics, the impulse based collisions and the geometry-based fluid dynamics. The dynamics can be computed using the Sequential Impulse algorithm or the Featherstone's multi-body algorithm. The latter is a preferred method, giving accurate results and enabling simple construction of kinematic trees. The simulation scenario is composed of environment definition and dynamical objects definitions. The environment can include ocean simulation, which is one of the main features of the software. The library provides a simple way of building entire robots through `class Robot`. Every robot is composed of links connected in a kinematic tree structure, actuators and sensors. The dynamics of a robot are computed using the Featherstone's multi-body algorithm. The geometry-based fluid dynamics computations (hydrodynamics and aerodynamics), which are a unique feature of the software, are based on an idea of using geometry of the rigid bodies to: a) approximate added mass and fluid dynamics coefficients; b) sum forces along the surfaces of bodies to enable realistic buoyancy calculation at the ocean surface, as well as drag forces depending on local fluid velocity (water jets, currents etc.). A type of required calculations is decided based upon a flag assigned to every rigid body in the simulation: a) `SURFACE_BODY` - no aerodynamics or hydrodynamics; 
b) `FLOATING_BODY` - hydrodynamics with buoyancy; c) `SUBMERGED_BODY` - hydrodynamics with buoyancy and added mass; d) `AERODYNAMIC_BODY` - aerodynamics.

### Sensors and actuators

Every type of sensor and actuator is defined in its own class. Sensors can be either _Scalar_ or _Vision_. The first group contains all sensors that output a single value or a vector of values, while the second type outputs a matrix of values (image). _Scalar_ sensors can be attached to the links of the robot or to its joints, depending on their type. All of them work with a definable frequency, can record a history of measurements and include a zero-mean Gaussian noise model. The actuators, like the sensors, can be attached to the links or to the joints of the robot. Creating new sensor or actuator types is done by means of subclassing.

### Realistic rendering

Another unique feature of the _Stonefish_ library is its custom rendering pipeline, closely coupled with the physics engine. The reasons of not using any of the available 3d graphics engines was to avoid bulkiness and deliver high quality ocean and underwater rendering, often missing or basic in the available open-source solutions.

### Building blocks

The currently implemented entities that can be used to create a simulation scenario are listed in the schematic below.

