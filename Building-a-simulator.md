### Types of simulators

The _Stonefish_ library is designed to build simulators for specific scenarios, by subclassing a minimal number of classes and overriding as few methods as possible. Depending on the functionality that is requested it can be as little as one class and one method. Moreover, there are two different kinds of simulators that can be built: a _console mode_ simulator and a _graphical mode_ simulator. A _console mode_ simulator does not provide any functionality that requires graphics, which includes not only visualisation of the simulated scenario but also simulation of cameras, lights, depth map based sensors and waves. This kind of simulators can run on platforms which do not conform to the minimum requirements of the rendering pipeline. The normal mode of operation of the simulators is graphical.

The _stonefish_ repository contains examples of both types of simulators in the "Tests" directory.

### Building a simple graphical simulator

The following steps have to be completed to create a simple graphical simulator:
1. Create a new `class MySimulationManager` being a subclass of `class sf::SimulationManager`.
2. Override method `void BuildScenario()` of the base class, **creating the whole simulation scenario inside**.
3. Create a *.cpp file with the `int main(int argc, char **argv)` function.
4. Include the header files: `#include <Stonefish/core/GraphicalSimulationApp.h>` and `#include "MySimulationManager.h"`.
5. Create and fill two structures of types `sf::RenderSettings` and `sf::HelperSettings`.
6. Create a new object of `class MySimulationManager`.
7. Create a new object of `class sf::GraphicalSimulationApp`, passing the previous one to the constructor, together with the structures defined before.
8. Use method `void Run()` from the second object.
9. Build application and link with libraries.
10. Run the simulator from the terminal.

Following the steps above should result in 3 new files: _main.cpp_, _MySimulationManager.h_ and _MySimulationManager.cpp_. The exemplary contents of these files are attached below. The simulated scenario is a ball bouncing on a flat surface.

_main.cpp_:
```
#include <Stonefish/core/GraphicalSimulationApp.h>
#include "MySimulationManager.h"

int main(int argc, char **argv)
{
    //Using default settings
    sf::RenderSettings s;
    sf::HelperSettings h;
    
    MySimulationManager manager(500.0);
    sf::GraphicalSimulationApp app("Simple simulator", "path_to_data", s, h, &manager);
    app.Run();

    return 0;
}
```

_MySimulationManager.h_:
```
#include <Stonefish/core/SimulationManager.h>

class MySimulationManager : public sf::SimulationManager
{
public:
    MySimulationManager(sf::Scalar stepsPerSecond);
    void BuildScenario();
};
```

_MySimulationManager.cpp_
```
#include "MySimulationManager.h"
#include <Stonefish/entities/statics/Plane.h>
#include <Stonefish/entities/statics/Sphere.h>

MySimulationManager::MySimulationManager(sf::Scalar stepsPerSecond) : SimulationManager(stepsPerSecond)
{
}

void MySimulationManager::BuildScenario()
{
    //Physical materials
    getMaterialManager()->CreateMaterial("Aluminium", 2700.0, 0.8);
    getMaterialManager()->CreateMaterial("Steel", 7810.0, 0.9);
    getMaterialManager()->SetMaterialsInteraction("Aluminium", "Aluminium", 0.7, 0.5);
    getMaterialManager()->SetMaterialsInteraction("Steel", "Steel", 0.4, 0.2);
    getMaterialManager()->SetMaterialsInteraction("Aluminium", "Steel", 0.6, 0.4);

    //Graphical materials (looks)
    int grey = CreateLook(sf::Color::Gray(0.5f), 0.3f, 0.2f);
    int red = CreateLook(sf::Color::RGB(1.f,0.f,0.f), 0.1f, 0.f);
    
    //Create environment
    sf::Plane* plane = new sf::Plane("Ground", 10000.0, getMaterialManager()->getMaterial("Steel"), grey);
    AddStaticEntity(plane, sf::I4());

    //Create object
    sf::Sphere* sph = new sf::Sphere("Sphere", 0.1, sf::I4(), getMaterialManager()->getMaterial("Aluminium"), sf::BodyPhysicsType::SURFACE_BODY, red);
    AddSolidEntity(sph, sf::Transform(sf::IQ(), sf::Vector3(0.0,0.0,-1.0)));
}
```

### Interacting with the external world

It is often necessary to interact with the simulation by means of a physical controller, internal code or external software. 

To implement control with a keyboard or joystick/gamepad of any type, it is necessary to subclass `class sf::GraphicalSimulationApp` (a _console mode_ simulator has no support for physical input). Inside this class some methods need to be overridden. When keyboard is to be used as a controller the methods to override are called `void KeyDown(SDL_Event* event)` and/or `void KeyUp(SDL_Event* event)`. If the joystick/gamepad support is to be implemented the methods to override are called `void JoystickDown(SDL_Event* event)` and/or `void JoystickUp(SDL_Event* event)` and/or `void ProcessInputs()`. The former two are used to service joystick button presses and the latter can be used to read joystick axes values. 

To implement interaction through internal or external code, it is necessary to override additional method in the class that contains the `void BuildScenario()` method. This method is `void SimulationStepCompleted()` and it is called by the physics engine after a single simulation step is completed. Code put in this method can interact with the simulated actuators and sensors, e.g., publish the data that they generate to external software and apply new set-points based on control algorithms or data received from external software.