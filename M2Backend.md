This class implements the functionality for drawing on an [[M2Canvas]]. It contains a form and a pen to draw on that form.\
It also uses the M2UndoLevel and M2UserAction classes to implement [[Undo]] functionality.

***

## The form class
A lot of the backend functionality is already included in the form class. It provides a way to draw with a pen by describing its movements.\
It is relatively easy to understand and use, but please note that unlike everything else in squeak, **form has a zero-based index**.

## Tools
Currently, there are three types of tools:

### Brushes
Examples: pencil, circle brush\
They modify the pen directly, giving it a different source form that is then drawn onto the form using a combination rule.

### Geometric Tools
Examples: circle, rectangle\
These use a temporary form that gets drawn onto using parametrised descriptions of geometric shapes.
These forms are then projected onto the main form.

### Text
This uses a temporary text morph that gets written into, which is then projected onto the main form.