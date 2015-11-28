The mouse is also a primary source of input for any desktop game. Though mostly used in FPS (First Person Shooter) games in the form of mouse look, they play an important role in the input stage of a game. This wiki page explains how to use mouse input in SilenceEngine. If you have extended from the `Game` class, then you don't have to do anything. Otherwise, you need to poll the input.

> It is recommended that you use the `InputEngine` which polls input from the keyboard, mouse and the controllers all at once. If you are extending from the `Game` class, then this is handled automatically for you.

This page doesn't explain about how engines work, if you want to read it, you can read it from the [[Engines that drive the game]] page.

## Mouse button states

It is important to understand the different states a key can be in, and the Mouse class supports input in three different states &mdash; _pressed_, _released_ and _clicked_. The difference between them is actually very small.

_Pressed_ refers to when the button is down. It can be that you pressed and held the button down, or you just tapped it for a shorter amount of time. This is also true for click input which you'll see in a later section in this page.

_Released_ refers to when the button is up, that is, it is not pressed, and you didn't tap it. It is the opposite of the pressed event, that is, the value is true if you didn't press, and is false if you pressed it. By default, the button is in the released state.

_Clicked_ is nothing but a _released_ event that occurred just after a _pressed_ event. You have to note that this is not dependent on the time, but the events. To control the time length of the click event, you have to control the polling rate.

## Polling the button input

The button input is actually polled from a big list of events that are received asynchronously from the window, when the event frame begins. In order to use that input in your game, the Mouse class provides you three methods &mdash; `isPressed()`, `isReleased()` and `isClicked()` that return the polled input in that frame.

```java
// Left click fire
if (Mouse.isClicked(Mouse.MOUSE_BUTTON_LEFT))
    doFire();

// Right click reload
if (Mouse.isClicked(Mouse.MOUSE_BUTTON_RIGHT))
    reloadAmmo();
```

SilenceEngine is not limited to the standard three button mouse, it supports gaming mice which has up to 8 buttons. In case your mouse has no extra buttons, then those buttons are simply reported as released. You can also query the Mouse class to know if the mouse buttons are pressed along with modifier keys by directly passing them to these methods.

```java
// Shift-Left click allows to fire rockets than standard ammo
if (Mouse.isClicked(Mouse.MOUSE_BUTTON_LEFT, Keyboard.KEY_SHIFT))
    doFireRockets();
```

However, if you pass in multiple modifier keys, then it will assume that you want to know if **ALL** of the modifiers are pressed along with the original key. If you want or, just use multiple queries and use the logical OR operator in an if statement.

## Cursor position and delta movement

Apart from these buttons, the Mouse class also supports the current cursor position, using the `getX()` and `getY()` methods. They return the position of the mouse in pixel coordinates, so you might need to project them using the camera to get world positions.

```java
// Follow the mouse!!
moveCenterTo(Mouse.getX(), Mouse.getY(), 240 * delta);
```

The above code allows the 2D entities to follow the mouse at the speed of 240 world units in a second. In the same way, the delta movement is also polled in the mouse. To access the delta movement, use the `getDX()` and `getDY()` methods.

```java
// Mouse look!
if (Keyboard.isPressed(Keyboard.KEY_SPACE))
{
    if (!Display.isCursorGrabbed())
        Display.grabCursor();

    camera.rotateX(Mouse.getDY() * speed);
    camera.rotateY(Mouse.getDX() * speed);
}
else
    Display.showCursor();
```

This snippet is used to add mouse look feature while pressing the SPACE key, which allows to look in any direction by simply moving the mouse in that direction. Just beware that these delta movement functions when called in a row just return zero.

## Scroll input

A mouse not only offers movement, and buttons, but it also has a scroll wheel which we can use, most probably used to say switch between menu states or in game weapons. For that purpose the Mouse class provides `getScrollX()` and `getScrollY()` methods.

```java
float scroll = Mouse.getScrollY();

// Increase the menu index if scrolled down
if (scroll < 0)
    menuIndex = (menuIndex + 1) % totalMenus;

// Decrease the menu index if scrolled up
else if (scroll > 0)
    menuIndex = (totalMenus + menuIndex - 1) % totalMenus;
```

You might wonder why there is `getScrollX()` method when there is only vertical scroll wheel. It is used for trackpads, where you can send scroll events by swiping with two fingers. This is all what the Mouse input offers in SilenceEngine.
