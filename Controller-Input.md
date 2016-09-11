Here you can have up to 16 controllers connected at the maximum, and each controller can have at max 31 buttons and 11 axes. And note that controllers rely on polling on all the backends, and the events for controllers are emulated. It is advised to use the polled input.

## Using Controller input

All the state of a controller is polled automatically every frame for connected controllers, and it is easy to get a list of controller codes. For that, you can use the `getConnectedControllers()` method of the Controller class.

~~~java
List<Integer> controllers = Controller.getConnectedControllers();
~~~

The list contains IDs of the controllers. You can use these IDs to index in to the `states` array in the Controller class to get the state of the controllers. For example, to get the first controller you can do the following.

~~~java
Controller.State state = Controller.states[Controller.CONTROLLER_0];
~~~

Here, `CONTROLLER_0` refers to the first controller. You can have up to `CONTROLLER_15` at the max. Once it is present, you can use it to get access to the state of buttons and axes it provides.

~~~java
if (state.connected)
{
    // Button A will start firing
    if (state.isButtonDown(Controller.BUTTON_A))
        // ... Fire here

    // Camera is controlled by right stick
    camera.rotateX(state.getAxis(Controller.AXIS_RIGHT_X).amount);
    camera.rotateY(state.getAxis(Controller.AXIS_RIGHT_Y).amount);
}
~~~

The axes are negative to left or up and positive to right or down. They are inclusive in the range -1.0 to 1.0 and are always normalized. A value of zero means the axis is not moved.

Both the `getButton()` and `getaxis()` methods will take the ideal controller codes if the controller is ideal. Otherwise they are treated as generic controller codes, that is, they take advantage of the mappings if present.

~~~java
Controller.Button button0 = state.buttons[Controller.BUTTON_0];
Controller.Axis   axis0   = state.axes[Controller.AXIS_0];
~~~

This is how you can get the raw or generic controller button and axis codes without the use of the mappings.

## The Ideal Controller

Since different controllers have different layouts, SilenceEngine chooses the layout below (similar to PS2) which makes it compatible with PS2/PS3/PS4/XBox 360/XBOX One and some other models. In the long run, this allows you to concentrate on a single set of button and axis codes, and make your game compatible with different controllers.

![Ideal Controller](screenshots/ideal_controller.png)

There are a lot of different types of controllers, with different layouts and button and axis codes, and it is not possible to detect it automatically. And since it is most common to find players interested in playing games using controllers, SilenceEngine supports controller input.

> **SilenceEngine tries to map the controllers to the _ideal_ controller, but if it is not, and your controller is a different one, please try to map it yourself, and let us know so we can add it to the engine so it will be detected.**

In case the controller is not ideal, do not panic, you can let the players configure the controller themselves, or you can map it yourself and contribute it to the engine.

## Self mapping the controller

In case the controller you have is not ideal controller, you can make it ideal, by finding out the button or axis codes of your controller (look for its documentation on the manufacturer website, or rely on events) and mapping them to the ideal controls. You can identify your device using the device name, number of buttons and axes it offers.

~~~java
String name = state.name;
int numButtons = state.numButtons;
int numAxes = state.numAxes;
~~~

Use the above properties to identify the device. But keep in mind, that the name is what the OS returns and not the manufacturer and product version, so it is not going to be 100% accurate. Once you identified, you can now use simple callbacks to find out which key is being pressed.

~~~java
private void onButton(int controller, int button, boolean down)
{
    // You can use the state to know whether the button is
    // an initial press, or held down.
    if (Controller.states[controller].buttons[button].state
                == InputState.PRESSED)
        log.info("Button " + button + " was pressed");
}

private void onAxis(int controller, int axis, double value)
{
    if (Controller.axes[axis].state == InputState.PRESSED)
        log.info("Axis " + axis + " was pressed");
}

SilenceEngine.input.addControllerButtonEventHandler(this::onButton);
SilenceEngine.input.addControllerAxisEventHandler(this::onAxis);
~~~

And with this, you can find out the mapping of the controller. You can then map it with the mapping as follows.

~~~java
Controller.Mapping buttonMap = state.buttonMapping;
buttonMap.map(rawCode, idealCode);
~~~

The same goes for `state.axisMapping` as well. Once you have done it, set `state.ideal` to `true` and then the controller will start using the ideal codes which are mapped. Make sure you contribute that to the engine, so it helps everyone.
