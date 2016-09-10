SilenceEngine also provides you with touch screen support when using the GWT or Android backends using the `Touch` class in the input package, and support for touch in the LWJGL backend will be added as soon as GLFW starts supporting it. Until then, you can either ask SilenceEngine to simulate touch, or rely on keyboard and mouse input.

## Touch simulation mode

Unlike mouse and keyboard, touch is not available on all the devices, and it might be only available on your phone while you use desktop to quickly test your game. In that case, enable touch simulation mode.

~~~java
SilenceEngine.input.setSimulateTouch(true);
~~~

When this is present, your mouse buttons act as fingers too, and the touch position is set to the position of the mouse. It is recommended that you add keyboard/mouse input to the game as well however.

## Touch finger states

It is important to understand the different states a touch can be in, and the Touch class supports input in three different states &mdash; _down (pressed)_, _up (released)_ and _tapped (first press)_. The difference between them is actually very small.

_Down_ refers to when the finger is touching the screen. It can be that you pressed and held the finger down, or you just tapped it for a shorter amount of time.

_Up_ refers to when the finger is released, that is, it is not pressed, and you didn't tap it. It is the opposite of the pressed event, that is, the value is true if you didn't press, and is false if you pressed it. By default, the finger is in the released state.

_Tapped_ is nothing but the first occurrence of _down_ event. You have to note that this is not dependent on the time, but the events.

## Multi-Touch support

SilenceEngine supports up to 10 touches at the same time. Though this is guaranteed in the Android backend, the GWT backend cannot guarantee the 10 maximum touches at the same time, as that is dependent on the browser.

The touches are stored in an array internally, and to get the information, you are required to run a loop.

~~~java
for (int i = Touch.FINGER_0; i <= Touch.FINGER_9; i++)
{
    InputState state = Touch.getFingerState(i);
    Vector2 position = Touch.getFingerPosition(i);
}
~~~

The input state is an enum, which says which state the touch is in. The values are `PRESSED`, `WAITING_FOR_RELEASE` and `RELEASED`. With this, you can know if the touch is just pressed, or it is continuously held down, or is it released.

Alternatively, there are also methods which return `boolean` just like Keyboard and Mouse classes do. The Touch class provides you three methods &mdash; `isFingerDown(int)`, `isFingerUp(int)` and `isFingerTapped(int)` that return the polled input in that frame.

## Event based touch input

Touch events will be available via callbacks too, and you need to add a `ITouchEventHandler` to the input device.

~~~java
private void onTouch(int finger, boolean down, float x, float y)
{
    // Do whatever you want when the event happens
}

// Add the event handler to the device
SilenceEngine.input.addTouchEventHandler(this::onMouseButton);
~~~

The event handlers are here due to request from the community, but we strongly recommend to use the polled input.
