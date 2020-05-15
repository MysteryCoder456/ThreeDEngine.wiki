## Here you will learn to draw shapes.

ThreeDEngine allows you to draw some common shapes very easily. You can also draw your own custom shapes using the `ThreeDEngine.face.Face` class, but we will get to that a little later.

To draw a shape on the screen, you have to import the `ThreeDEngine.draw` module using:
```py
from ThreeDEngine import draw
```
The `ThreeDEngine.draw` module contains the functions to draw basic shapes.

To draw a cube at a certain coordinate of a certain size, you can use the `draw.cube()` function. The first argument is the position of the bottom left corner, the second is the size of the cube, third is the color (in tuple), and the last optional argument is whether you want to only outline the cube.
```py
# Be sure to import the glm module for vec3's and vec2's
draw.cube(vec3(25, -25, 20), vec3(50, 50, 50), (0, 255, 0), True)
```
The code above produces the following result:
![Cube with outline](https://i.ibb.co/N66VtcY/Screen-Shot-2020-05-15-at-5-00-31-PM.png)

If you remove `True` from the arguments, then you get the following result:
![Cube filled](https://i.ibb.co/dP2N2tS/Screen-Shot-2020-05-15-at-4-59-28-PM.png)