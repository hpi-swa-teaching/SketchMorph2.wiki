# Welcome to the SketchMorph2 wiki!
This package contains a flexible backend and user friendly Morphic frontend for image editing within Squeak.\
To get an overview about this project, have a look at this wiki, where some of the design choices are explained.

## Components of this Project

**Obacht:** Some of these component descriptions are outdated since the summer term 2021.

### The [[SketchMorph2-Core]] Package
Name of the package; includes the backend and frontend

#### [[MorphicMonet]]
The frontend; handles the user interface and displays the [[M2Canvas]]

#### [[M2Backend]]
The backend; handles user interaction from the frontend

### The [[SketchMorph2-Tools]] Package
This category implements all the Tools and Shapes in Morphic Monet

### The [[SketchMorph2-Tests]] Package
The tests; comprised of two classes that contain tests for various aspects of the project


## The [[Undo]] functionality
As how this works might not be completely intuitive at first glance, we explained it in a little more detail [[here|Undo]].