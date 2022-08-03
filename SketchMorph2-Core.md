#### [[MorphicMonet]]
The frontend; handles the user interface and displays the [[M2Canvas]]
This name was chosen as a collective term for all frontend functionality.

The MorphicMonet class contains code for setting up the UI and functions requiring file system interaction.

Currently, the UI consists of a menu bar and the [[M2Canvas]].

#### Menu Items
The menu buttons are instanciated every time the frontend is opened. Each button has a specific class to generate it, containing at least the label and action. There are two types of menu items. To provide a common interface, the classes that generate them are both subclasses of the M2MenuItem class.
### M2CheckBoxMenuItem
The subclasses of this class generate buttons with a checkbox, i.e. to toggle the filling of geometric forms.
##### M2IconMenuItem
These generate buttons with an icon. Those buttons are used to select tools.

#### [[M2Backend]]
The backend; handles user interaction from the frontend