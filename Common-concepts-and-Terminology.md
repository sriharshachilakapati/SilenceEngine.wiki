SilenceEngine is not only a game engine, but also a platform, and thus it has some concepts which are abstracted across native platforms, and some terminology. This wiki page will help you understand them. Let's first start with **game** and move on as we need other concepts.

## What is a _Game_?

A game is a state machine, and is split into many states. There are common states like startup state, where you show your logos, etc., the main menu state which displays the main menu in the game, the loading state which loads the required resources and shows a loading screen, the game screen, the game over or winning states, credits states etc., Simply put, a game is a collection of game states.

It is also the main application of the SilenceEngine platform. Everything that you program will be contained in the game. All the application level events will be handled by the Game class. You must need a class extending the `Game` class in order to start the game on any platform.

More on the game will be explained in the next section.

## The _Backend_(s) and _Device_(s)

SilenceEngine is a cross-platform game engine, so it must take care of the platform specific oddities. So in the core, SilenceEngine has a set of classes (interfaces and abstract classes) that define behavior for low level operations that have different ways on different platforms. These classes are called as _devices_.

Now a _backend_ is an implementation of these devices for a particular platform. For each platform, we have a separate backend which implements the devices for that platform. For example, we have the _lwjgl-backend_ for the desktop platform, the _gwt-backend_ handles the HTML5 platform, and the _android-backend_ implements these devices for the android platform.

By switching these backends, game binaries will be generated for each platform which launches the game on the particular platform. The linking of the backend and the engine will happen at _Runtime_. Wait, we got another term! Let's postpone it until we explain the _Launchers_.

## The _Launcher_(s)

As you already know, each platform has a different entry point. Desktop programs have a main method, GWT programs needs to `implement` an interface, and Android apps need to extend from the `Activity` class. A launcher in SilenceEngine is just a separate class in separate module, which has the platform specific entry point.

The purpose of the _launcher_ classes is to start the correct _runtime_ and start the game with it. The only line of code you'd see is this in that class.

~~~java
AndroidRuntime.start(new MyGame()); // Android
LwjglRuntime.start(new MyGame());   // Desktop
GwtRuntime.start(new MyGame());     // HTML5
~~~

All these above mentioned runtimes are official runtimes, and are developed along with the engine. There are some other platform specific details here, but those are not that important. Often, you will generate these classes with the project creator tool.

## What does the _Runtime_ do?

The _Runtime_(s) also belong in the backends, and have two responsibilities. The first responsibility is that it should link the device implementations to the `SilenceEngine` class fields, so they can be accessed by the engine and the developer (that means you).

The second responsibility is that it should start the platform specific event loop, or the main game loop, and should invoke the `SilenceEngine.gameLoop` object in the engine. This makes the game actually responsive. This is what the Runtime does, and is always bundled with the backend.
