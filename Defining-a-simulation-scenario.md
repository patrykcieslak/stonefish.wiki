### Components of a simulation scenario
The simulation scenario is built inside the `void BuildScenario()` method of `class SimulationManager`. It is composed of definitions of (the following order should be used during implementation):
1. Physical and graphical materials
2. Environment type (ocean, ground)
3. Environment geometry (static and dynamic)
4. Robots:
    - Links
    - Joints
    - Sensors
    - Actuators

### Defining materials
There are two kinds of materials that can be defined: physical and graphical. Physical materials define properties of bodies such as density and restitution and thus allow for automatic calculation of mass and inertia, based on geometry. There is also a mechanism to define friction character between bodies, by setting static and dynamic friction coefficients between all possible material pairs. On the other hand, graphical materials define how the objects are rendered, thus they only exist in graphical mode simulations. All materials are rendered with a Cook-Torrance model, parametrised by reflectance, roughness, metallicity and reflection factor (0.0 = no reflections, 1.0 = mirror). Additionally, it is possible to attach a texture to a material, which will be used as reflectance (multiplied by the reflectance colour). It should be noticed that physical and graphical materials are not connected, i.e., an arbitrary pair can be applied to each body.

Use the following code to define physical materials:
```
getMaterialManager()->CreateMaterial("Aluminium", sf::Scalar(2791), sf::Scalar(0.7));
getMaterialManager()->CreateMaterial("Steel", sf::Scalar(7891), sf::Scalar(0.9));
```

The above definition of materials requires the following definition of friction interaction:
```
getMaterialManager()->SetMaterialsInteraction("Aluminium", "Aluminium", sf::Scalar(0.5), sf::Scalar(0.2));
getMaterialManager()->SetMaterialsInteraction("Steel", "Steel", sf::Scalar(0.5), sf::Scalar(0.2));
getMaterialManager()->SetMaterialsInteraction("Aluminium", "Steel", sf::Scalar(0.5), sf::Scalar(0.2));
```

Use the following code to define a graphical material:

`int red = CreateLook(sf::Color::RGB(1.f,0.f,0.f), 0.1f, 0.0f, 0.f, "texture.png");`

### Building the environment

### Adding dynamical objects

### Building a robot