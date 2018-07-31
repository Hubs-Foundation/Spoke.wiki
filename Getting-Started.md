# Installation

Use `npm` to install `spoke`.

`$ npm install -g spoke-test-cli`

# Starting a new spoke project

Run the `spoke` command with a path to a directory. Spoke will create the directory if it doesn't exist and will initialize it with some assets. It will then open your browser with the spoke interface.

`$ spoke ~/a/path/of/your/choosing/parthenon/`

# Let's build the Parthenon!

Spoke comes with a handy architecture kit with building blocks that you can use to build many types of buildings and spaces. The project also comes with an example scene that you can start with.

Let's try to build the Parthenon. Here's what you'll end up with after we're done.

[image of complete parthenon]

Pillars are a defining feature of the Parthenon, so let's start with that. 

1. Click on the "Pillars" folder under "ArchitectureKit" in the Asset Explorer.
2. Drag and drop the "Pillar1x4_5Rnd" model into the Viewport

![A scene with a pillar](https://i.imgur.com/mTGZska.png)

The models in the architecture kit are all blank by default, so that you can color and texture them to your liking. Let's customize the pillar with a new texture.

1. Right-click on the pillar in the Hierarchy and click on "Edit Prefab".
2. Click on the "Pillar1x4_5RndShape" node in the Hierarchy
3. Click on "Save As..." in the "Standard Material" component in the Properties panel.
4. Save the material in the Parthenon directory. Call it "limestone".
5. Click on the file selector button on the "Base Color Texture" property.
6. Choose the "ArchMods_Limestone_Base_Color" file from the "Parthenon" directory.
7. Save the material.
8. Save the scene. Call it "pillar".
9. Return to the original scene.

![A scene with a customized pillar](https://i.imgur.com/XctOaa9.png)

Now that we've got a customized pillar, let's create a group of three of them and cap them with a square pillar.

1. Select the pillar and type `Ctrl+D` to duplicate it.
2. Move the pillar two steps away.
3. Do that one more time to create three pillars.
4. Drag and drop "Pillar1x4_Sq" into the Viewport.
5. Right-click on it and click "Edit Prefab".
6. Click on "Pillar1x4_5SqShape" in the Hierarchy.
7. This time, click on "Load..." and select the material file we saved earlier.
8. Save the scene as "square-pillar"
9. Return to the original scene.
10. Rotate, scale and move the square pillar so that it sits on top of our three round pillars.

![A scene with pillars and a capstone](https://i.imgur.com/OAkgCgs.png)

You've probably noticed the ends of our pillars are open. Let's close them with trim blocks.

1. Drag and drop "TrimCapFull" from the Asset Explorer.
2. Edit the model and give it our limestone material.
3. Return to the original scene and rotate, scale and move the trim cap to the end of the square pillar
4. Duplicate the cap and move it to the other end of the square pillar.
5. Finally, save the scene as "pillars".

![Pillars with end caps](https://i.imgur.com/Rou4hhC.png)

Now that we've created our own building block for three pillars, let's use it to build the parthenon.

1. Create a new scene.
2. Drag and drop "Floor4x4x1_5Bloc" into the Viewport.
3. Edit it and give it our limestone material.
4. Save the scene and return to the original scene.
4. Duplicate the floor five times and move them into place.
2. Drag and drop "pillars" into the Viewport.
3. Duplicate the pillars three times and move them into place.
1. Drag and drop "StairsFlt2x2x1_5Bloc" into the Viewport, edit it and give it our limestone material.
1. Return to the original scene and save it as parthenon.




