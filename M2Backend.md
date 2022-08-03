This class implements the functionality for drawing on an [[M2Canvas]]. It contains a form and a pen to draw on that form.\
It also uses the M2UndoLevel and M2UserAction classes to implement [[Undo]] functionality.

***

## The form class
A lot of the backend functionality is already included in the form class. It provides a way to draw with a pen by describing its movements.\
It is relatively easy to understand and use, but please note that unlike everything else in squeak, **form has a zero-based index**.

