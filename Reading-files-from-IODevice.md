As of SilenceEngine version 1.0.1, there is only support for reading files, writing is still unsupported. To do that, SilenceEngine provides an interface `IODevice` and the implementation accessible at `SilenceEngine.io` object.

## The Reader objects

Due to cross platform limitations (I'm looking at you GWT), we do not use the Java's built-in `java.io.Reader` class. Instead, SilenceEngine provides custom readers using the `IODevice` which you can get like this.

~~~java
FileReader  fReader = SilenceEngine.io.getFileReader();
ImageReader iReader = SilenceEngine.io.getImageReader();
~~~

There is no special reader for sounds, because we do not have an internal representation for the sounds. They will be handled by the audio device. But for images, you can read them into `Image` objects and inspect their pixels and also manipulate them before creating a texture from it.

All readers reads the files in asynchronous environment, again due to the limitations of the web platform. Blocking IO causes the player to see warning dialogs from the browsers which is not good.

## Reading files using FileReader

The `FileReader` allows you to read the file either as a text file or as a binary file. Once it loads, you will receive the data in a `UniCallback`. The callbacks are only fired in the next update before rendering the next frame.

~~~java
fileReader.readBinaryFile(filePath, directBuffer ->
{
    // directBuffer is an instance of DirectBuffer class
    // You can now manipulate the bytes in that buffer.
});

fileReader.readTextFile(filePath, text ->
{
    // text is a String, it is the content of the file.
    // Do whatever you want here.
});
~~~

There will be only one `FileReader` instance. The actual loading will happen in a separate thread, but you are ensured that callback is called on the same thread that your game runs on.

## Reading images using ImageReader

The image reader reads the binary image data into a two dimensional array of pixels in RGBA format, and each pixel is represented as a `Color` object. You can also read from a file path, or from a `DirectBuffer` loaded already via the file reader.

~~~java
imageReader.readImage(filePath, image ->
{
    // image is an instance of the Image class, provides access
    // to the pixels inside that image. You can create a texture
    // from this now.
});

imageReader.readImage(directBuffer, image ->
{
    // This is an image which is read from the DirectBuffer memory.
});
~~~

This is how you read images and files using the `IODevice`. All the operations on the `IODevice` are abstractions for all the platforms, and hence you can work with IO in all the platforms with the same API.

Reading a lot of resources in this manner can make the game look clumsy and you will soon get an issue called as Callback Hell, a very well known issue in the web world. To work around that, SilenceEngine provides a ResourceLoader class. Continue reading about the ResourceLoader in the [[Using the ResourceLoader]] page.
