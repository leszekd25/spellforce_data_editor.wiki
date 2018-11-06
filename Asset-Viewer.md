**Asset Viewer**

**Note**: This functionality only comes with version provided from with_viewer branch.

Asset Viewer is a tool which allows for previewing nearly every 3D model, animation, sound and track from the game. It also allows data extraction, and comes with synchronized view, which links 3D scene with currently selected element in GameData editor.

Requirements: OpenGL 3.3, working audio.

**First use**

You won't be able to use Asset Viewer until you provide it where the game is on the disk. Select Manager -> Specify game directory... and choose the folder where Spellforce.exe is placed. The viewer will pre-process game asset data and memorize game location, it will take a few seconds. After that, you will be allowed to use the viewer.

**Viewer modes**

As of 6.11.2018, there are 6 viewer modes: Meshes, Animations, Synchronized, Music, Sounds and Messages. The first 3 are Visual modes, the last 3 are Audio modes.

**Meshes**

Upon selecting mode Meshes, the main list will populate with all meshes found in the game. Selecting a mesh from the list will display it in the 3D view.

**Animations**

Upon selecting mode Animations, the main list will populate with all animated meshes found in the game. Selecting a mesh from the list will display it in the 3D view, and will populate the secondary list with all animations deemed suitable for selected mesh. Selecting an animation will play it in the 3D view.

**Notes**: There are meshes listed which do not have assigned geometry, and as such can't be loaded and displayed. Some meshes have incorrectly assigned animations on the animation list due to simple selection process, since meshes alone aren't assigned animations, and the naming convention is not 100% consistent.

**Synchronize with editor**

Upon selecting mode Synchronize with editor, the viewer will go into standby mode. Selecting any element in Gamedata editor will display its visual representation in the 3D view.

**Categories 7 to 14**: 3D model of a selected item.

**Categories 18 to 23**: 3D animated model of a selected unit, including its equipment. Note that the secondary list will populate with animations for this unit, which you can select and play.

**Categories 24 to 26**: 3D model of a selected building.

**Categories 34 to 36**: 3D model of a selected object.

**Music, Sounds and Messages**

Upon selecting mode Music or Sounds, the main list will populate with list of audio files for respective categories. For mode Messages, you will also need to select secondary mode from the following: Male, Female, RTS Battle, RTS Workers, NPC, each with separate audio list.

**3D View**

To move camera in 3D space, you must first press and hold left mouse button over the 3D view. Holding W/S while holding LMB will move the camera forwards/backwards. Moving the mouse while holding LMB will rotate the camera accordingly.

**Time Panel**

All modes except Meshes feature a Time Panel. For Visual modes, it allows to play/stop displayed animations, and to specify time of an animation. For Audio modes, it allows to play/stop loaded audio file, and specify time for it.

**Extract Buttons**

You can extract all available assets from game .pak files using Extract buttons. Depending on selected mode:

**Meshes**: 3D models (.msb), textures (.dds)

**Animations**: 3D model skins (.msb), skeletons (.bor), bone tree description (.bsi), textures (.dds), animations (.bob) (note that this works in Synchronized mode)

**Music, Sounds, Messages**: audio files (.mp3, .wav)

All files will be placed in editor binary directory, with respect to original file structure.