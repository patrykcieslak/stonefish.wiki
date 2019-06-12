### Immediate-mode graphical user interface

This simulation software uses a concept of an immediate-mode GUI which is displayed in the simulation window. It is a non-retained user interface which means that the programmer is responsible for all data management and the GUI is always rendered based on the current data. The GUI offers a few basic widgets to enable displaying and manipulating simulation parameters. There is a standard implementation of the GUI, displayed on the left side of the window, which can be overwriten or enhanced. If the keyboard handling has not been changed the GUI can be hidden/shown using the 'h' key.

### Customising the GUI

To customise the GUI, the `class GraphicalSimulationManager` has to be subclassed and the method `void DoHUD()` has to be overwritten. Every widget has to use a unique `sf::ui_id`, which allows for identification of active GUI elements.

The available widgets include: 
* _Panel_ - a box that may be used to group items visually.
* _Label_ - a static text
* _ProgressBar_ - an indicator which shows progress in form of a partially filled rectangle
* _Button_ - a momentary button that can be pressed
* _Slider_ - a slider that can be used to set a continuous parameter
* _CheckBox_ - a checkbox that can be used to enable/disable options
* _TimePlot_ - a plot which can display data from one or more sensor channels, with a common time axis
* _XYPlot_ - a plot which can display a relation between two sensor channels

Example of creating a button widget (note: `class MySimulationApp` is a subclass of `class GraphicalSimulationApp`):
```
void MySimulationApp::DoHUD()
{
    GraphicalSimulationApp::DoHUD(); //Keep standard GUI

    sf::ui_id button;
    button.owner = 0; //e.g. id of a panel
    button.index = 0; //e.g. id of a widget on the panel
    button.item = 0; //e.q. id of an option on a list

    if(getGUI()->DoButton(button, 200, 10, 200, 50, "Press me"))
        code_to_execute;
}
```