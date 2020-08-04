This class implements the functionality for drawing on an [[M2Canvas]].
It contains a form and a pen to draw on that form.

***

## Tools
Currently, there are two types of tools:

### Brushes
Examples: pencil, circle brush\
They modify the pen directly, giving it a different source form that is then drawn onto the form using a combination rule.

### Geometric Tools
Examples: circle, rectangle\
These use a temporary form that gets drawn onto using parametrised descriptions of geometric shapes.
These forms are then projected onto the main form.

***

This class also uses the M2UndoLevel and M2UserAction classes to implement [[Undo]] functionality.
