## v1.0

v1.0 release targets a very specific use case: I want to take a URL from Sketchfab or Poly, or my own existing GLTF file, and turn it into a usable Hubs scene. This means:
  - I can walk around in the scene
  - Objects will not fall through the floor
  - Users will not spawn on top of one another
  - There is reasonable lighting and skybox
  - A nice screenshot is generated for me for the carousel + embeds
  - I don't need my own hosting for the assets
  - There's a landing page I can point people to in order to check it out

Things that will also be possible to do in this release, just due to the feature set:
  - Compose multiple GLTF resources into a single scene (eg adding "props" from Sketchfab into a scene, or your own GLTF files)
  - Exporting the scene to a GLB for use outside of Hubs

This release will dial back Spoke to a "Beginner" mode, which hides the Asset Explorer, "Add" and "Remove" component buttons, and "Add node" from hierarchy. (For now, this just means turning these areas off in code.) These features should be flipped dark, and re-enabled when we launch 2.0 that will be focused on more sophisticated scene authoring.

In this model, each node always has at most one component (beyond the transform.) Icons in the hierarchy are determined by the first component on the node. (For example, if its a light component, it has a light icon.)

We'll add a big "Add" button to the bottom right of the viewport, that will let the user add from the following object types:

- Skybox (at most one allowed in scene)
- Light (pulls out to light types)
- Spawn point
- 3d model
  - User can enter a URL or choose from a file explorer.
  - If they enter a URL, its assumed to be a GLB/GLTF URL or a Sketchfab/Poly URL which needs to be resolved via reticulum. For the URL case, the asset is downloaded into a new "imports" folder in the project folder and linked in automatically.

v1.0 supports nav mesh generation, and the nav mesh is also embedded into the exported GLB as a collision mesh for physics objects. (Objects will go through walls but not the floor)

Animations from Sketchfab/Poly models should be enabled via animation behaviors automatically (if possible.)

Scene can be exported as a Hubs scene, or a secondary action allows exporting to GLB.

Architecture Kit is released separately and promoted from Hubs and probably within Spoke too. There is a tutorial showing a user how to download the kit, customize the textures using Substance Player, and then copying the kit into the Spoke project folder in order to build a space. I don't feel like prefab/variant functionality gates the kit: you can customize the texture using Substance Player before copying the kit into the project, and slapping together a scene is pretty easy to do by just manually placing every piece and using duplicate object.

## v1.1

Add support for skyboxes that are 360 images, cube maps, and stretch goal of 360 videos.

## v1.2

Support for media objects. Allow user to specify a URL for media, or if they log in they can upload media files to our hosting. Ideally media objects will have a preview (2d image, or mesh) and will implicitly be interactable. We'll also need to update Hubs so that if there are media-loader objects in the scene, they are not automatically inflated, but are network spawned by the first person to enter the room (since they have network state.)

Support for adding sticky zones.

## v1.3

Add support for adding a super spawner. Probably pretty easy after 1.2 works.

## v1.?

General UX improvements to consider slotting in anywhere before 2.0: multi-select, basic grouping in hierarchy view, perspective/orthographic toggle, front/left/side camera toggle, center view on object/origin, pivot point adjustment, hide/show all side panels, quad viewports, snap-to-ground.

## v2.0

Finally introduce "Advanced" mode. The primary goal of advanced mode is to allow more sophisticated GLTF scene composition in Spoke.

Turning on "Advanced" mode will re-enable:

- Asset explorer
- All components
- Component Add/Remove button
- Add generic "Add Node" option
- Material editor
- Prefabs/variants

v2.0 will also introduce the new scene format.

