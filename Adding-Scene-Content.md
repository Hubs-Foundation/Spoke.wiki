Objects are added to Spoke and can be customized by changing their properties. Different types of objects have different properties available to them (for example, a light will have an ‘intensity’ property, but a 3D model won’t). Most objects will have transform properties, which represent the physical position in the space. You can modify the position, rotation, and scale of items by using the ‘Properties’ panel in the bottom right corner of the screen, or by using the handles in the viewport. You can change which control is applied to an object selected in the scene with the buttons in the top left corner of the display.

Your main path to adding content to a scene is through the Assets panel. Using the Assets panel, you can add content from your local computer, by searching the media browser, or linking to urls of files on the web. The Elements tab allows you to create objects without specifying properties. You can also create objects that contain specific properties by using the ‘Models’, ‘Videos’ or ‘Images’ tab to search. The ‘My Assets’ tab stores models, images, or videos that you have uploaded to your account from your local machine. 

![The assets panel, open in the Spoke editor, to show objects that can be added to the scene](https://cdn.glitch.com/d89f9d2c-d2fd-4ece-a4b7-2c3eaeecc88e%2Fassets.jpg)

The assets panel can be expanded and collapsed to make more room in the viewport as you work. In the top bar of the assets panel, you can select between different asset types in the drop down menu, and add specific filters to narrow down searches. 

## 3D Models 
The bulk of Spoke scenes are usually composed of 3D models that make up the environment. Spoke allows you to search 3D content from the [Google Poly](http://poly.google.com) platform and from [Sketchfab](http://sketchfab.com), but if you have existing .glb or .glTF models, you can upload those to your asset library as well. 

![A variety of 3D models that result from searching Sketchfab in Spoke for 'Benches'](https://cdn.glitch.com/d89f9d2c-d2fd-4ece-a4b7-2c3eaeecc88e%2Fbenches.jpg)

## Adding Images
Images can be added to Spoke with a 2D projection or a 360 degree equirectangular projection, which is a format that could be used as a skybox or other type of scene background. You can upload images from your own computer or use the built-in search tool from within Spoke to find media online. You can also use gifs in your scene. 

![A 360 equirectangular projection used in a scene to surround the user as if they were present where the photo was taken](https://cdn.glitch.com/d89f9d2c-d2fd-4ece-a4b7-2c3eaeecc88e%2FImageSpoke.png)

## Adding Video 
You can link to online videos in Spoke to create a permanent player for video content. It is worth noting that the current behavior for videos in Spoke can be configured to automatically play and loop, but you cannot currently change the video that is linked after the scene is published to Hubs. If you want to temporarily add a video that can be removed, you may want to consider adding it to Hubs and pinning it to your room instead. 

Spoke attempts to automatically play any type of streaming video content or live stream. YouTube and Twitch URLs usually work well for streaming if you want to have a permanent link to an ongoing feed in your scene. 

_If you want to use additional types of feeds, such as a screen or window share from your desktop or your webcam feed, you can add these after you create a Hubs room with your scene. Currently, screen and camera sharing cannot be instantiated inside of Spoke. _

## Creating 3D Model Spawners
If you want to create a room that has a specific 3D object that people can make copies of, you can create a ‘Spawner’ element. This can be helpful for making it easy to have a scene that can allow multiple people to quickly get their own copies of the same object. To do this, you will want to copy the URL of the model that you want, create a ‘Spawner’ element from the **Asset panel > Elements** tab, and paste the URL into the properties box. 

![Mercury, Venus, Earth, and Mars sit over a sign that says 'Cloneable planets - grab one for yourself!'](https://cdn.glitch.com/d89f9d2c-d2fd-4ece-a4b7-2c3eaeecc88e%2FSpawner.jpg)

## Lights and Skyboxes
Lights and skyboxes can significantly impact the ambience of your scene. Unless you have started from a template that removed the default elements, you should have a skybox in your scene when you begin. Lights can be set to have different colors, and be either point lights, directional lights, spotlights, ambient lights, or hemisphere lights.