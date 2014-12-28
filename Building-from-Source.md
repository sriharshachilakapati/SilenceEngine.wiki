This wiki page explains how to build SilenceEngine from the source. The entire project is based on Gradle build system, so you have to install Gradle first.

The first step is to download the whole project as a ZIP from [here](https://github.com/sriharshachilakapati/SilenceEngine/archive/master.zip). Then extract the downloaded archive and go into the SilenceEngine directory and execute this command from there.

    gradle clean build

That's it, the `SilenceEngine.jar` will be produced in `build/libs/` directory, go grab it. Also copy the `lwjgl.jar` `disruptor.jar` `lwjgl-natives.jar` `jogg-0.0.7.jar` and `jorbis-0.0.17-2.jar` from the main `libs` directory because SilenceEngine relies on them.