This wiki page explains how to build SilenceEngine from the source. The entire project is based on Gradle build system, and the repository has a gradle wrapper to make building easy. Make sure you have Java 8 installed before continuing.

The first step is to download the whole project as a ZIP from [here](https://github.com/sriharshachilakapati/SilenceEngine/archive/master.zip). Then extract the downloaded archive and go into the `SilenceEngine` directory and execute this command from there.

    gradlew clean build javadoc

That's it, the `SilenceEngine.jar` will be produced in `build/libs/` directory, go grab it. Also copy the `lwjgl.jar` and `lwjgl-natives.jar` from the main `libs` directory because SilenceEngine relies on them.
