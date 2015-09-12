The keyboard is the primary source of input for a desktop game, even though the game relies on mouse and or controller input too. This wiki page explains how to use keyboard input in SilenceEngine. If you have extended from the `Game` class, then you don't have to do anything. Otherwise, you need to poll the input.

> It is recommended that you use the `InputEngine` which polls input from the keyboard, mouse and the controllers all at once. If you are extending from the `Game` class, then this is handled automatically for you.

This page doesn't explain about how engines work, if you want to read it, you can read it from the [[Engines that drive the game]] page.

## Key button states

It is important to understand the different states a key can be in, and the Keyboard class supports input in three different states &mdash; _pressed_, _released_ and _clicked_. The difference between them is actually very small.

_Pressed_ refers to when the key is down. It can be that you pressed and held the key down, or you just tapped it for a shorter amount of time. This is also true for text input which you'll see in a later section in this page.

_Released_ refers to when the key is up, that is, it is not pressed, and you didn't tap it. It is the opposite of the pressed event, that is, the value is true if you didn't press, and is false if you pressed it. By default, the key is in the released state.

_Clicked_ is nothing but a _released_ event that occurred just after a _pressed_ event. You have to note that this is not dependent on the time, but the events. To control the time length of the click event, you have to control the polling rate.

## Polling the key input

The key input is actually polled from a big list of events that are received asynchronously from the window, when the event frame begins. In order to use that input in your game, the Keyboard class provides you three methods &mdash; `isPressed()`, `isReleased()` and `isClicked()` that return the polled input in that frame.

```java
// Movement of character
if (Keyboard.isPressed('w'))
    // ...

if (Keyboard.isPressed('s'))
    // ...

if (Keyboard.isPressed('a'))
    // ...

if (Keyboard.isPressed('d'))
    // ...

// Jump only allowed once!
if (onGround && Keyboard.isClicked(Keyboard.KEY_SPACE))
    // ...
```

As you saw in the above example, the methods allow both characters, and also predefined constants to retrieve the polled input. All these methods allow extra parameters that can be used to check the modifier keys.

```java
if (Keyboard.isPressed('v', Keyboard.KEY_LEFT_CONTROL))
    // Left-Ctrl + V is pressed, so do something
```

However, if you pass in multiple modifier keys, then it will assume that you want to know if **ALL** of the modifiers are pressed along with the original key. If you want or, just use multiple queries and use the logical OR operator in an if statement.

## Text input

The text input is a bit different from the normal input, and in this case, the keyboard class simply delegates the text input events it receives from the window to the registered text listeners.

```java
private void textListener(char[] chars, int codePoint, int mods)
{
    // Do something with the input
}

Keyboard.registerTextListener(this::textListener);
```

You might be wondering why there is an array of characters when there is a single code point, that is because some asian languages have multiple characters in Java for a single unicode code point. The mods are nothing but a bitfield containing all the modifier keys.

## Controlling the input poll rate

The input poll rate can be controlled by setting the `auto-poll` property of the input engine to false, and then using a timer to poll it from time to time. So if you want to run the keyboard input at only 30 times per second while the game runs at it's own time frame, you can do this.

```java
SilenceEngine.input.setAutoPoll(false);

GameTimer pollTimer = new GameTimer(1/30f, TimeUtils.Unit.SECONDS);
pollTimer.setCallback(() ->
{
    // End the previous frame, and start a new frame
    SilenceEngine.input.endFrame();
    SilenceEngine.input.startFrame();

    // Start the timer if still not in auto poll mode
    if (!SilenceEngine.input.isAutoPoll())
        pollTimer.start();
});
pollTimer.start();
```

This allows you to only let the input time frame for a specific amount of time. However, you are warned that the already polled data is present, and the calls to the retrieve methods returns the previously polled value until polled again. This is particularly useful if you want to set the time for a clicked event.
