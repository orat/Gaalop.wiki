## Configure

### lwjgl V2 based

There is a builtin Visualizer available based on lwjgl (opengl based gaming engine) which shows point clouds in an external window.

A configuration property is shown in the "Visualizer" tab. You can configure where native libraries from lwjgl are searched. Choose the appropriate directory depending on the used operating system (libraries for linux, windows and apple os are shiped with gaalop).

If this is done, choose "Visual Code inserter" in the Combobox to configure the "VisualCodeInserter" (right side of the main window). 

#### Features
- Recording into animated gif-files

#### How to use it

To visualize multivectors (MVs) you have declare in the DSL which MV should be visualized. To do this use the prefix ":". Additional Colors can be specified:

```
:Green;
:A = x1-0.5*(d14*d14)*einf;
```

#### Implementation details
- Native libs for osx, linux and windows are bundled and during runtime automatically copied into a temp-folder. A configuration of a folder with native libs is not needed.
- With newer JDK versions the visualization does not work any more, because of incompatibilites of the libraries. This is an open issue.

#### Limitations
- fix window size 800x600 points
- geometric objects are shown as point clouds only (no surface rendering)

### lwjgl V3 based 

### Java native based 2d

There is a 2d-visualizer implemented based on plain java which can be used to work with the compass ruler algebra (2dcga).

You have to choose "Visual Code inserter 2d" in the Combobox to configure the "VisualCodeInserter" (right side of the main window). 

This visualizer is used in the book “Introduction to Geometric Algebra Computing”, CRC Press, Taylor & Francis Group 2019, [GeometricAlgebraComputingBook](https://www.amazon.com/Introduction-Geometric-Algebra-Computing-Computer/dp/1498748384) from Dietmar Hildenbrand.

### ganja.js based

It is possible to generate code for ganja.js

#### Limitations
- Line strength for conics must be set by hand (scaling of the objects) 
- max. dimension is 8

### external javascript based impl

Experimentally, in development is a java script based visualization, server based and running in a browser window. It visualizes data which is written into a json file.

#### Gaalop Settings
- VisualCodelnserter:Visual Code Inserter
- Optimization:Table-Based Approach 
- CodeGenerator:json export 

#### Export and Usage
- Copy the generated JSON export into the assets folder of the visualizer.
- Rename the file to jsonexport.json (replace the existing file).

#### Starting the Visualizer
- A local server is required to run the visualizer.
- If Python is installed, you can start the server by running server.bat.
- The visualizer will then be available in your browser at http://localhost:80.

#### Notes
- The visualizer has mainly been tested with Firefox.
