## Configure

### lwjgl V2 based

There is a builtin Visualizer available based on lwjgl (opengl based gaming engine) which shows point clouds in an external window.

The main configuration property to use it is shown in the "Visualizer" tab. You have to configure where native libraries from lwjgl are searched. Choose the appropriate directory depending on the used operating system (libraries for linux, windows and apple os are shiped with gaalop).

If this is done, choose "Visual Code inserter" in the Combobox to configure the "VisualCodeInserter" (right side of the main window). 

#### Features
- Recording into animated gif-files

#### Limitations
- fix window size 800x600 points
- geometric objects are shown as point clouds only (no surface rendering)

### Java native based 2d

There is a 2d visualizer implemented based on plain java which can be used to work with the compass ruler algebra (2dcga).

You have to choose "Visual Code inserter" in the Combobox to configure the "VisualCodeInserter" (right side of the main window). 


### ganja.js based

It is possible to generate code for ganja.js