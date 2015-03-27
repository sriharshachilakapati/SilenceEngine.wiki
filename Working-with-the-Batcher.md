Hello, welcome back to the SilenceEngine wiki! Last time, I didn't explain you about a class, the `Batcher`, which I'll explain thoroughly in this page. Though SilenceEngine provides Object oriented classes that wrap OpenGL cleanly, you will have to write a lot of code just to render a small geometry onto the screen. This is one of the problems that got introduced with the modern OpenGL. Though modern ways like VAOs and VBOs give the maximum performance, it will be comfortable to use the good old fixed function pipeline, a.k.a., the Immediate mode rendering which is now deprecated.

In this context, SilenceEngine provides you with the `Batcher`. It is an abstraction that simulates the Immediate mode, making you comfortable but uses VAOs and VBOs under the hood, also giving the performance. Most of the time, you will use the default batcher instance that get's passed as one of the arguments to the `render` method of your game, you are not limited to use only that, and you can freely create as many `Batcher` instances as you want. Okay, enough of this long walls of text descriptions, let us dive into it.

##The Primitive

Before understanding the batcher, you need to understand the `Primitive`. It is an enumeration of available OpenGL primitives that you can render. Here is it's declaration.

```java
public enum Primitive
{
    POINTS         (GL_POINTS),
    LINES          (GL_LINES),
    LINE_LOOP      (GL_LINE_LOOP),
    LINE_STRIP     (GL_LINE_STRIP),
    TRIANGLES      (GL_TRIANGLES),
    TRIANGLE_FAN   (GL_TRIANGLE_FAN),
    TRIANGLE_STRIP (GL_TRIANGLE_STRIP);
}
```

As you can see, those are the primitives you can render using the Batcher. This wiki is not going to explain all those primitives and what each one does, this page is only here for the explanation of the batcher.

##Rendering Triangles

In this section, we are going to draw a very basic triangle onto the screen using the batcher. I'll show you the code first, and explain it later on.

```java
batcher.begin(Primitive.TRIANGLES);
{
    batcher.vertex(0, 0.5f);
    batcher.color(Color.CORN_FLOWER_BLUE);

    batcher.vertex(-0.5f, -0.5f);
    batcher.color(Color.INDIAN_RED);

    batcher.vertex(0.5f, -0.5f);
    batcher.color(Color.OLIVE_DRAB);
}
batcher.end();
```

Interesting right? Here's how it would look on the screen when run.

![first-triangle](https://github.com/sriharshachilakapati/SilenceEngine/blob/master/wiki-screenshots/triangle.png)

Wow! You have drawn a nice lovely colored triangle! It's now time to understand the above written code.

##Understanding the code

Whenever rendering, the `Batcher` should be notified that you are going to start rendering, by calling it's `begin` method with a `Primitive` that you want to use to render the vertices.

```java
batcher.begin(Primitive.TRIANGLES);
```

In the above line, you are telling the batcher that you want to render triangles. That means every three vertices you pass in the order are formed into a triangle.

> It is also possible to omit the primitive and just call `batcher.begin();` and in that case, the Batcher will assume that you are using TRIANGLES by default.

Once you finish rendering, you'll call the `end` method of the batcher. That means you are telling it to flush your rendering to the GPU.

> Internally batcher collects all the vertex data in four giant VBOs and flushes all of the data at ones. This minimizes the no. of draw calls and increases the performance.

Next you see two new methods in the above example, `vertex` and `color`. These methods are used to define the geometry. There is also two more such methods `texCoord` and `normal` to define the texture coordinates and the normals. If you haven't specified them, it is okay, only the `vertex` method is necessary to define the geometry.

These methods have a lot of overloads, so make sure to check the source code for now (documentation will come when LWJGL3 comes out of alpha stage). Have fun drawing graphics!!