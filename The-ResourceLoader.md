SilenceEngine features a resource loader that allows you to show a loading progress bar while the game is loading the resources in the background. This loading is done from a secondary thread so that the main window will keep responding to input and other events. Here is how the resource loader looks.

![Resource Loader](https://github.com/sriharshachilakapati/SilenceEngine/blob/master/wiki-screenshots/resource-loader.png)

It is a very simple progress bar ui that shows the engine or the game's logo, a progress bar for loading progress, and a message saying what is being loaded at the current moment. Starting from defining how to tell it what resources should be loaded, this page explains everything related to the resource loader.

## Defining Resources

The ResourceLoader gives you id's for every resource that you need to load, which you can use to get the loaded resource object once loading is complete. This is how you add the resources to the list of to be loaded resources.

```java
ResourceLoader resourceLoader = new ResourceLoader();

int textureID = resourceLoader.loadResource(Texture.class, "resources/texture.png");
int fontID1   = resourceLoader.loadResource(TrueTypeFont.class, "Times New Roman");
int fontID2   = resourceLoader.loadResource(TrueTypeFont.class, "resources/FREEBSC_.ttf");
```

There is also another overload of the `loadResource` method that takes a `FilePath` instead. The difference is that the string version only loads the resources from the classpath, whereas the `FilePath` version will allow you to ask to load external files as well. These methods return immediately with a resource ID, without actually loading the resource.

## Loading the Resources

The resources are not actually loaded until you call the `startLoading` method on the resource loader instance. This method blocks the game flow, and enters it's own rendering loop where the progress is rendered. Once the loading is complete, it returns the control to the calling method.

```java
resourceLoader.startLoading();
```

And here, only the resources that have the loading helpers registered are loaded. If for any type of resource the helper is not registered, then the loading never completes.

## Defining custom load helpers

The ResourceLoader allows you to define your own load helpers, allowing you to load your own resources using the resource loader in a background thread (Ofc, with OpenGL context). This is how you write a load helper and register it.

```java
private static void loadHelper(FilePath path, ResourceLoader loader)
{
    IResource resource = // load the resource here
    loader.putResource("myresource", path, resource);
}

ResourceLoader.setHelper(MyResource.class, MyResource::loadHelper);
```

Simple isn't it? The only requirement is that your resource should implement the IResource interface, and implement a dispose method. Then you need to register that method to be called when resulting resource is of type MyResource.
