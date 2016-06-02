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
