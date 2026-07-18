For this tutorial you will need:
* The Sims 1
* [The Sims Transmogrifier](https://web.archive.org/web/20111109090310/https://www.thesimstransmogrifier.com/Transmogrifier.htm)
* [Blender](https://www.blender.org/)
* [TS1 Renderer](https://github.com/mixsims/ts1-renderer)
* [TS1 Compiler](https://github.com/mixsims/ts1-compiler)

To replace the sprites in an object, you need to export an objects description from The Sims Transmogrifier. For this tutorial, we have cloned "diningtable2x1". You will need to export with all zooms and channels, and turn off bmp compression. Save the xml file in a new folder.

![tmogexport](https://github.com/mixsims/ts1-renderer/assets/167040362/e805d906-d420-4cae-90d1-c4cc1c8307aa)

The add-on is used through a panel in the right sidebar of the 3D view. Select the "The Sims" tab, and then press setup on the panel. Save your blend file in the folder with the exported xml and name it the same as the xml file.  

Press compile to check that your object can be compiled without problems. If there's an issue, it's better to find out now and fix it. The renderer and compiler are not full object editors, you will need to edit your xml or object with other programs, to make other changes or to prepare them for replacing sprites.

Since we're making a 2x1 table, set the x dimension to 2. This object uses flipped sprites, which means only 2 angles are rendered, and the other 2 are flipped. Turn off Render NW and Render SW so we can do the same.  
Alternatively you can add all 4 rotations to the objects draw groups by pressing the Add Rotations button. This lets you render all 4 rotations and the object will use them. You can find out more on the [[Adding all 4 rotations to an object]] page.

In the xml file we can see that this object is using sprite ids 100 and 101. Set the base sprite id to 100 so that we will replace these sprites in the object. Multi tile objects will have consecutive sprite IDs per tile, starting from the base.  
Not all existing objects have draw groups set up the right way for this addon. See [[Managing sprite IDs and draw groups]] for more information.

![ui](https://github.com/mixsims/ts1-renderer/assets/167040362/24aa7336-6972-4593-adf8-41f4af16e8f5)

Now we can make the model. For this tutorial I will just be using a few cubes. If you need help with the size and position, you can turn on visibilty of the "The Sims Object Bounds" in the object list. This shows the total size of the tiles that your object is taking up. A table in The Sims needs to be about 0.84 units tall.

You can press the "Set resolution and camera" button to set the active camera and image size to The Sims 1 dimensions. Activate the camera [and zoom 1:1](https://github.com/user-attachments/assets/6a8d24f4-3a9c-44e1-930d-ca78a41b77b1) to see how your object will look in-game. Press the compass buttons to rotate the camera to that direction. If you want you can parent lights to "The Sims Rotation Origin" object so that they will follow the camera.

![blenderviewport](https://github.com/mixsims/ts1-renderer/assets/167040362/512350b2-b905-4a30-bab9-ee7225912948)

TS1 Renderer currently only supports rendering with Cycles. Set the rendering settings how you would like. Turn off the noise threshold and denoising for best results. The sample count does not need to be huge. Use [GPU acceleration](https://docs.blender.org/manual/en/latest/render/cycles/gpu_rendering.html) if you can otherwise rendering will take a long time.

<img width="347" height="450" alt="Blender cycles settings" src="https://github.com/user-attachments/assets/4aed5ada-1efc-433e-9f5e-126304590809" />

Now press render, split, update xml and compile. Once you know everything is working you can turn on the auto options to do these in sequence automatically. If we set everything up right our object should be done. It will now be available in-game to use. Do not use The Transmogrifiers import function; the compiler produces the updated iff file.  
If the game or The Transmogrifier can't find your file and isn't showing any changes, you may have an issue involving admin permissions. [Check here for more information](https://github.com/mixiate/ts1-renderer/wiki#compiler-issue-with-admin-permissions).

![tmogviewer](https://github.com/mixsims/ts1-renderer/assets/167040362/835b20c8-587a-49a8-ba98-9f0aeba505d2)
