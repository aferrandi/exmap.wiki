A **function** in Exmap calculates a result [map](Maps) from map arguments.
It is equivalent to a function in a spreadsheet, the difference being that a function in Exmap acts on maps, a function in a spreadsheet application acts on cells.

![Functions](https://github.com/aferrandi/exmap/blob/master/docs/functions.png)

For example the function in the figure (**times**) multiplies the maps **Weight** and **number** to calculate the map **total weight**.

As in a spreadsheet application, functions are the fundamental bricks of formulas.

# Arguments

Functions can have one (**unary**) or two (**binary**) arguments.

# Operation mode

What to do with simple binary functions, when the argument maps do have partially different keys?
* **Union** operation mode keeps all the keys of both maps, using default values for the missing values.
* **Intersection** operation mode keeps only the values for which there are keys in both maps.

 

