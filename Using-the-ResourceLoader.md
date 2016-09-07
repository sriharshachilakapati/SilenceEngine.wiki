Due to the asynchronous nature of the HTML5 platform, all the IO has been made asynchronous in SilenceEngine as well. However, it doesn't suit the games, especially in the Java world, and you are soon expected to get into an issue like this.

~~~java
fileReader.readTextFile(file1, text1 ->
{
    percentage = 33.34f;
    // Use text1 here

    fileReader.readTextFile(file2, text2 ->
    {
        percentage += 33.34f;
        // Use text2 here

        fileReader.readTextFile(file3, text3 ->
        {
            percentage = 100f;
            // Use text3 here
        });
    });
});
~~~

With more and more number of files, this will generate a problem called as callback hell, which is so common in the JavaScript world. To solve this situation, SilenceEngine provides a `ResourceLoader` class which does the loading for you.

## Defining Resources

The basic idea of the loader is that you first define all the resources that you want to load, and once loading is done, you will claim the loaded resources all at once. And the good part is that the loader is capable of loading any resource which implements the `IResource` interface.

~~~java
ResourceLoader loader = new ResourceLoader();
long textureID = loader.define(Texture.class, textureFilePath);
long soundID   = loader.define(Sound.class, soundFilePath);
long myResourceID = loader.define(MyResource.class, resFilePath);
~~~

Yes, you can implement a class that implements the `IResource` interface, and have the resource loader load it for you. You have to define a helper for that.

## ResourceLoader Helpers

The ResourceLoader doesn't know how to handle the loading of custom resources, and you have to teach it. To do that, I'll show an example of a XML resource.

~~~java
public class XmlResource implements IResource
{
    public XmlTag root;

    public XmlResource(String xml)
    {
        root = Xml.parse(xml);
    }

    public static void loadHelper(FilePath file,
                                ISubmitter<XmlResource> submitter)
    {
        FileReader reader = SilenceEngine.io.getFileReader();
        reader.readTextFile(file, xmlString ->
        {
            // Submit the loaded resource to the loader
            submitter.submit(new XmlResource(xmlString), file);
        });
    }

    @Override
    public void dispose() {}
}
~~~

This class implements the load helper method, now it is time to tell the resource loader to use this method to load the resources. To do that, you can use the `ResourceLoader.setHelper()` method.

~~~java
ResourceLoader.setHelper(XmlResource.class, XmlResource::loadHelper);
~~~

And that is how you register custom resource types with the loader. You have to set the helper before you attempt to load the resource, otherwise you are going to get a crash.

## Loading the resources

Now that you have defined your resources, you have to start loading them. Since this is asynchronous, you will get the game update and render events as usual. You define the resources first, and check whether the loading is done or still in progress. Once done, you retrieve the resources using the IDs that were returned when you defined the resources.

~~~java
// Start the loading asynchronously.
loader.start();

// In the game update event
if (loader.isDone())
{
    Texture texture = loader.get(textureID);
    Sound sound = loader.get(soundID);
    MyResource myResource = loader.get(myResourceID);

    // Do whatever you want with these resources
}

// In the game render event
if (!loader.isDone())
{
    final float progress = loader.getPercentage();

    // Draw the progress to the screen here, it ranges
    // from 0 to 100 inclusive.
}
~~~

Usually it is recommended that you create a game state for the game loading process. Once done, store the resources in an object, and pass it to the new game state. This completes the resource loading process and the basics section.

Continue with coding your game, or read about getting input starting at [[Keyboard Input]], [[Mouse Input]], [[Touch input]] and [[Controller Input]] in the next section of the wiki.
