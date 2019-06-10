### Structure of a simple simulator

The _Stonefish_ library is designed to build simulators for specific scenarios, by subclassing a minimal number of classes and overriding as few methods as possible. Depending on the functionality that is requested it can be as little as one class and one method. Moreover, there are two different kinds of simulators that can be built: a _console mode_ simulator and a _graphical mode_ simulator. A _console mode_ simulator does not provide any functionality that requires graphics, which includes not only visualisation of the simulated scenario but also simulation of cameras, lights, depth map based sensors and waves. This kind of simulators can run on platforms which do not conform to the minimum requirements of the rendering pipeline. The normal mode of operation of the simulators is graphical.

The following steps have to be completed to create a simple graphical simulator:
1. Create a new `class MySimulationManager` being a subclass of `class sf::SimulationManager`.
2. Override method `void BuildScenario()` of the new class, creating the whole simulation scenario inside.
3. Create a *.cpp file with the `int main(int argc, char **argv)` function.
4. Include the header files: `#include "MySimulationManager.h"` and `#include <Stonefish/GraphicalSimulationApp.h>`.
5. Create and fill two structures of types `sf::RenderSettings` and `sf::HelperSettings`.
6. Create a new object of `class MySimulationManager`.
7. Create a new object of `class sf::GraphicalSimulationApp`, passing the previous one to the constructor, together with the structures defined before.
8. Use method `void Run()` from the second object.
9. Build application and link with libraries.
10. Run the simulator from the terminal.

The _Stonefish_ repository contains examples of simulators in the _Tests_ directory.

### Interacting with the external world

It is often necessary to interact with the simulation by means of a physical controller, internal code or external software. 

To implement control with a keyboard or joystick/gamepad of any type, it is necessary to subclass `class sf::GraphicalSimulationApp` (a _console mode_ simulator has no support for physical input). Inside this class some methods need to be overridden. When keyboard is to be used as a controller the methods to override are called `void KeyDown(SDL_Event* event)` and/or `void KeyUp(SDL_Event* event)`. If the joystick/gamepad support is to be implemented the methods to override are called `void JoystickDown(SDL_Event* event)` and/or `void JoystickUp(SDL_Event* event)` and/or `void ProcessInputs()`. The former two are used to service joystick button presses and the latter can be used to read joystick axes values. 

To implement interaction through internal or external code, it is necessary to override additional method in the class that contains the `void BuildScenario()` method. This method is `void SimulationStepCompleted()` and it is called by the physics engine after a single simulation step is completed. Code put in this method can interact with the simulated actuators and sensors, e.g., publish the data that they generate to external software and apply new set-points based on control algorithms or data received from external software.