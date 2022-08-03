## MorphicMonet
This name was chosen as a collective term for all frontend functionality.
This handles the user interface and displays the [M2Canvas](https://github.com/hpi-swa-teaching/SketchMorph2/wiki/SketchMorph2-Core#m2canvas)

The MorphicMonet class contains code for setting up the UI and functions requiring file system interaction.

Currently, the UI consists of a menu bar and the [M2Canvas](https://github.com/hpi-swa-teaching/SketchMorph2/wiki/SketchMorph2-Core#m2canvas).

### Menu Items
The menu buttons are instanciated every time the frontend is opened. Each button has a specific class to generate it, containing at least the label and action. There are two types of menu items. To provide a common interface, the classes that generate them are both subclasses of the M2MenuItem class.
#### M2CheckBoxMenuItem
The subclasses of this class generate buttons with a checkbox, i.e. to toggle the filling of geometric forms.
#### M2IconMenuItem
These generate buttons with an icon. Those buttons are used to select tools.

## M2Backend
This class implements the functionality for drawing on an [M2Canvas](https://github.com/hpi-swa-teaching/SketchMorph2/wiki/SketchMorph2-Core#m2canvas).\
It also uses the M2UndoLevel and M2UserAction classes to implement [[Undo]] functionality.

#### The form class
A lot of the backend functionality is already included in the form class. It provides a way to draw with a pen by describing its movements.\
It is relatively easy to understand and use, but please note that unlike everything else in squeak, **form has a zero-based index**.

## M2ViewPort
This holds the form shown to the user in the [canvas](https://github.com/hpi-swa-teaching/SketchMorph2/wiki/SketchMorph2-Core#m2canvas), which is the backend form, scaled according to the current zoom factor.

## M2Canvas
This is an ImageMorph that displays the [viewPort](https://github.com/hpi-swa-teaching/SketchMorph2/wiki/SketchMorph2-Core#m2viewport)'s form to the user and handles mouse input that it relays to the [backend](https://github.com/hpi-swa-teaching/SketchMorph2/wiki/SketchMorph2-Core#m2backend).

## M2Layer
This class implements the new layer system. This allows the user to draw, edit and rename different layers and also the user can hide/show and toggle between layers. 