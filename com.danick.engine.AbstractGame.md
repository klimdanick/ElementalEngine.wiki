# the AbstractGame object is an abstract class that is used to build a game around.

Methods:

--------------------+--------+-----------------------------------+--------------------------------------------------------------------------------+
methode type        |  name  |  parameters                       | discription                                                                    |
--------------------+--------+-----------------------------------+--------------------------------------------------------------------------------+
public abstract void| init   | GameContainer gc, renderer r      | contains the code that runs at the beginning of the game                       |
public abstract void| update | GameContainer gc, float dt        | contains the code that runs every frame (dt = milliseconds between two frames) |
public abstract void| render | GameContainer gc, renderer r      | contains the code that renders the graphics (also run every frame)             |
--------------------+--------+-----------------------------------+--------------------------------------------------------------------------------+