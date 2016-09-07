The keyboard is the primary source of input for a desktop game, even though the game relies on mouse and or controller input too. This wiki page explains how to use keyboard input in SilenceEngine.

## Key button states

It is important to understand the different states a key can be in, and the Keyboard class supports input in three different states &mdash; _down (pressed)_, _up (released)_ and _tapped (first press)_. The difference between them is actually very small.

_Down_ refers to when the key is down. It can be that you pressed and held the key down, or you just tapped it for a shorter amount of time. This is also true for text input.

_Up_ refers to when the key is released, that is, it is not pressed, and you didn't tap it. It is the opposite of the pressed event, that is, the value is true if you didn't press, and is false if you pressed it. By default, the key is in the released state.

_Tapped_ is nothing but the first occurrence of _down_ event. You have to note that this is not dependent on the time, but the events.

## Polling the key input

The key input is actually polled from a big list of events that are received asynchronously from the window, when the event frame begins. In order to use that input in your game, the Keyboard class provides you three methods &mdash; `isKeyDown()`, `isKeyUp()` and `isKeyTapped()` that return the polled input in that frame.

~~~java
// Movement of character
if (Keyboard.isKeyDown(Keyboard.KEY_W))
    // ...

if (Keyboard.isKeyDown(Keyboard.KEY_S))
    // ...

if (Keyboard.isKeyDown(Keyboard.KEY_A))
    // ...

if (Keyboard.isKeyDown(Keyboard.KEY_D))
    // ...

// Jump only allowed once!
if (onGround && Keyboard.isKeyTapped(Keyboard.KEY_SPACE))
    // ...
~~~

As you saw in the above example, the methods allow predefined constants to retrieve the polled input. All the constants are static fields in the `Keyboard` class. Even modifier keys have the constants, so you can combine checking for modifiers too.

## Event based Keyboard input

It is also possible to get the keyboard input via event handlers. The handlers can be registered using the `InputDevice` object.

~~~java
private void onKeyEvent(int keyCode, boolean down)
{
    // Do whatever you want to with the key input here
}

IKeyEventHandler handler = this::onKeyEvent;

// Register the event handler
SilenceEngine.input.addKeyEventHandler(handler);

// Unregister the event handler
SilenceEngine.input.removeKeyEventHandler(handler);
~~~

From then, the events will be reported to the handler method. It is possible to add as many handlers as you want. Also keep a note, the object having that handler can only be garbage collected after you remove the event handler.

## Text input support

SilenceEngine supports text input on Desktop and Html5 backends, which can be used to implement the text widgets inside the game.

~~~java
SilenceEngine.input.addTextEventHandler(chars ->
{
    // chars is a sequence of characters, or a char[]
    // This is constructed from Unicode code points, so
    // using any transliteration API of the system are
    // supported.
});
~~~

This is how you handle the keyboard input in SilenceEngine.
