SilenceEngine uses OpenAL to provide support for 3D sounds. You can use OpenAL yourself using the functions defined in `SilenceEngine.audio` device, or you can use the object oriented wrapper classes in the `com.shc.silenceengine.audio.openal` package. In this wiki, we are going to learn how to load the sounds and play them. We will learn about adding a position to the sound in a later page.

## AudioFormat and Compatibility checking

There are different file formats, and SilenceEngine cannot provide support to all the file formats as the support is provided by the backends, and the support is dependent on the platform. To know if a platform has support for a file type, use the following code.

~~~java
if (SilenceEngine.audio.isSupported(AudioDevice.AudioFormat.MP3))
    // The platform supports MP3 files
~~~

If the file is supported, it can be decoded by the platform's audio device implementation. Different backends provides support for `OGG`, `WAV`, `MP3` and `WEBM` formats.

> Though the file format support is dynamic, all the backends assure support for `OGG` and `WAV` file formats.

It is best to have the sounds in OGG format so that you get compression support. The support for checking is provided when all the backends did not support a standard format. Now it is guaranteed that `OGG` and `WAV` plays in all the backends.

## Decoding the audio file into OpenAL Buffer

The file loading is taken care by the platform's AudioDevice implementation, because each platform relies on different libraries for decoding the file. Loading the sound is done like this.

~~~java
SilenceEngine.audio.readToALBuffer(AudioFormat.OGG, file, buffer ->
{
    // buffer is an instance of ALBuffer class. Use it as you wish.
});
~~~

SilenceEngine provides a wrapper over this which will make it easier to play if you are not comfortable using low level solution like OpenAL.

## Playing buffers using Sound class

SilenceEngine provides a Sound class which allows you to easily play the sounds in OpenAL buffers. It has a constructor which accepts an OpenAL buffer.

~~~java
Sound sound = new Sound(buffer);
sound.play();
~~~

You can call `play(true)` to play the sound endlessly, in a loop. There is also a `stop()` method to stop the sound.

## Loading through ResourceLoader

You can use the ResourceLoader to load resources by specifying the type as `Sound` or `ALBuffer`. Use the one which makes sense to you.

~~~java
long id = loader.define(Sound.class, filePath);
~~~

For more information on using the resource loader, see the wiki page [[Using the ResourceLoader]]. Playing these sounds in a 3D environment is explained in [[Playing sounds in 3D]] page.
