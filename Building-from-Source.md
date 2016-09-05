SilenceEngine has the backends included in the main project, so you need to include the platform specific tools installed too. The GWT is downloaded as part of the process, but you need to install the JDK 8 and the android SDK. You need an Android SDK with API level greater than 21 for the build to work.

Then download the latest source, and from the root directory, open up a terminal and run the following command.

~~~bash
$ ./gradlew clean build javadoc
~~~

This cleans the project directory, builds it and also generates the JavaDoc documentation. First time it takes a large time (2-3 minutes depending on your network speed) because it has to download the GWT compiler. This only happens on first compile, and only if you haven't compiled any games with SilenceEngine.

If you import this project into your IDE, you can launch the tests too. For android, just launch the `MainActivity` in the `tests-android` module. For GWT, execute the following command and navigate to `http://localhost:8080/tests-gwt/` in your browser.

~~~bash
$ ./gradlew superDev
~~~

Note the capital 'D' in that command. For running the tests on desktop, you can start the specific launcher (there are one launcher per test) in desktop module.

Once this is built, you can use the Project Creator with this directory so the updated binaries are copied into the new game project libs directory.

The generated artifacts are as follows:

| Module            | Artifact(s) Location                                             |
|-------------------|------------------------------------------------------------------|
| `silenceengine`   | `/silenceengine/build/libs/silenceengine.jar`                    |
|                   | `/silenceengine/build/libs/silenceengine-sources.jar`            |
|                   | `/silenceengine/build/libs/silenceengine-javadoc.jar`            |
|                   | `/silenceengine/build/libs/silenceengine-resources.jar`          |
| `backend-lwjgl`   | `/backend-lwjgl/build/libs/backend-lwjgl.jar`                    |
|                   | `/backend-lwjgl/build/libs/backend-lwjgl-sources.jar`            |
|                   | `/backend-lwjgl/build/libs/backend-lwjgl-javadoc.jar`            |
| `backend-gwt`     | `/backend-gwt/build/libs/backend-gwt.jar`                        |
|                   | `/backend-gwt/build/libs/backend-gwt-javadoc.jar`                |
| `backend-android` | `/backend-android/build/outputs/aar/backend-android-debug.aar`   |
|                   | `/backend-android/build/outputs/aar/backend-android-release.aar` |

There are a few issues with setting up your project manually, as SilenceEngine depends on some of the assets which are deployed as a separate JAR artifact. Not only that, they need to be extracted into the WAR root for HTML5 builds and the assets directory for Android builds.

Another issue is that Android doesn't support Java 8 prior to Nougat, and we use Retrolambda to backport Java 8 to Java 6 on Android.

All these issues will make creating a project manually harder. That is the reason we made the [Project Creator](https://github.com/sriharshachilakapati/SEProjectCreator/) which makes it extremely easy to create the project. Read how to use it on [[Creating a new Project]] page.
