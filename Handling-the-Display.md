The `display` is nothing but the window in which the game runs. As a developer you might need to make changes to your display, and to do that, we provide access to it's implementation through the `IDisplayDevice` interface which is available from `SilenceEngine.display`.

You can assume that the display is the window in desktop version, the canvas in the Html5 version and fullscreen in the Android version. Let's list out the functions of the display device.

  - __`SilenceEngine.display.centerOnScreen();`__

      Centers the display window on the screen. This only affects the display on the Desktop platform. On Android, the display is the full screen, and on Html5, it is a canvas, so it is excluded on android and html5.

  - __`SilenceEngine.display.close();`__

      This method calls the dispose handlers and closes the display and also the game. This method is also only a desktop method, because the game closes when the player closes the tab in html5, and on android it is illegal to terminate application programmatically causing a crash.

  - __`SilenceEngine.display.getAspectRatio();`__

      This method returns the aspect ratio of the display. This is the result of width of display divided by the height of the display. Note that the width and height are not in pixels but are in the screen coordinates offered by the platform.

  - __`SilenceEngine.display.setTitle(String);`__

      This method allows to change the title of the display. This works on Desktop and Html5 platforms but not the Android. On Desktop, the window title is changed. On Html5, the value of the `<title>` tag in the HTML document is changed.

  - __`SilenceEngine.display.setIcon(FilePath);`__

      This method allows you to change the default window icon. This also affects the Html5 tab favicon. On android however you are expected to replace the file in `MyGameAndroid/src/main/res/drawable/ic_launcher.png` with your icon. The best recommended resolution for the icon is 64x64 pixels. Desktop accepts any texture format (not `.ico` or `.icns`, but a `.png` or such) and the Html5 accepts either `.png` or `.ico` formats.

  - __`SilenceEngine.display.setFullscreen(boolean);`__

      This method switches between the full screen state of the display. This works on Desktop and Html5 backends. On Html5, the display will wait to turn to fullscreen until the first key press or mouse click event is recognized. Android just ignores this setting and will always be fullscreen.

These are the most important methods of the display in SilenceEngine game. There are other methods too, which you can find in the [JavaDoc](http://silenceengine.goharsha.com/javadoc/index.html?com/shc/silenceengine/core/IDisplayDevice.html) for the engine.
