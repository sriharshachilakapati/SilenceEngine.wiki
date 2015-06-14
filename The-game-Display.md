Simply put, the `Display` is a class that manages the default game window. Along with the window, it also manages the OpenGL context. This class is designed to look like the LWJGL2's `Display` class, which went missing in LWJGL3. There are three main most important methods in this classes.

  - **create()**
  - **update()**
  - **destroy()**

## Creating the Display

The display needs to be created before you start rendering anything onto the screen. This is done with the `Display.create()` method, like this.

```java
Display.create();
```

By default, the created window will not be visible, so you set it's parameters, and call it's show method to make it visible on the screen. For example, this creates a **1280 x 720** window which is centered on the screen.

```java
Display.create();
Display.setSize(1280, 720);
Display.setTitle("My Display");
Display.centerOnScreen();
Display.show();
```

This creates the display window, sets it's size and title, centers it on the screen and makes it visible.

> If you are wondering where to create the Display, the short answer is, you don't. The Display is automatically created for you when you initialize the GraphicsEngine. Though the Display belongs to the core package, it is initialized by the GraphicsEngine because a window is also a handle for OpenGL context.

## Updating the Display

To prevent the display window from being un-responsive, and also to make your drawings show up on the screen, you need to update the window. This is done by simply calling the `Display.update()` method. This method swaps the display buffers, and asks the GLFW library to poll the window events, making the display window respond to the native window events.

```java
Display.update();
```

This method is also managed by the `GraphicsEngine` and is called whenever a frame ends. So normally, you don't call it on your own. However, this method is listed here for the sake of completion, and it maybe useful for those who design their own `Game` class and rely on pure OpenGL for their applications.

> You have to make sure that the Display is not updated twice in a frame, if you do that (call update twice), then the FPS drops by half, as you are trying to swap the buffers two times. On devices with Intel cards, this also results in the screen being black, as Intel GPUs do not skip empty frames.

## Destroying the Display

The display window must be destroyed when you are about to quit the game. This is done by simply calling `Display.destroy()` method. Fortunately, this is also called when calling the `dispose` method on the GraphicsEngine. Usually you will use the `Game.end()` instead.

```java
Game.end();
```

That will simply end the game, dispose the resources, and dispose all the engines. Then it does the cleanup, and destroys the display window and terminates the JVM.

## The 'Dirty' flag

Often times when you want to switch the window state, like changing between fullscreen and windowed modes, disabling or enabling the resizing ability, or changing the video mode on the monitor that display is on, the window will be flagged as **dirty**. That means, any VAOs you are using should be reconstructed, because those operations will trigger re-creation of the display as GLFW doesn't allow to change those properties of the Display window after it's creation.

```java
if (Display.wasDirty())
    recreateVAOs();
```

The dirty flag will be cleared once the display get's updated again. So if you are not checking the dirty flag every frame, then you are gonna get a `GLException$InvalidOperation` when you bind the lost VAO. The trick is to check if the vao is actually exists before you did that.

```java
if (!vao.isValid())
    vao = new VertexArray();
```

> This is only necessary if you are using your own VAOs. The VAOs used by the Batcher and the StaticMesh instances are automatically recreated once they became invalid.

The above check is only necessary for VAOs, as except for VAOs, every other OpenGL objects can be shared across the contexts, so there is no need to reload all other resources. You may however need to bind your programs and textures again.
