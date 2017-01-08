Since SilenceEngine 1.2.6, there is now support for writing to files, on the LWJGL and the Android backends. This is not supported in the GWT backend since HTML5 does not support a file system.

To do that, we first need to get a `FileWriter` (not the one from `java.io` package) and use its methods to write data to files. We support writing both text data and also binary data.

~~~java
FileWriter writer = SilenceEngine.io.getFileWriter();

// Writing to text file
writer.write(text, filePath, false /* append */, onSuccess, onError);

// Writing to binary file
writer.writer(buffer, filePath, false /* append */, onSuccess, onError);
~~~

Here the `onSuccess` is a `SimpleCallback` which is called when the writing is successful. You can also specify to append the data or overwrite the file. The `onError` is a `UniCallback<Throwable>` which returns an exception if something error happened.

You can also omit the callbacks and get a `Promise<Void>` as the result.

Continue with coding your game, or read about getting input starting at [[Keyboard Input]], [[Mouse Input]], [[Touch input]] and [[Controller Input]] in the next section of the wiki.
