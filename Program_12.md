Turtle : 

We’re going touse the turtle module to draw on the screen a little.  Take a few minutes to get familiar with turtle.
Experiment with turning left and right, and drawing lines. Keep in mind that when we are drawing a box, or a circle, the direction of the turtle may not be at the angle we intend.


Some of the skills we’re going to need is are 

● turtle.right( angle )

● turtle.forward( distance )

● turtle.circle( radius )

In some of the classes we want to create a class that draws a filled shape. In which case we need to use turtle.fillcolor(color), turtle.begin_fill(),and turtle.end_fill()

Creating our super class : Create a solution for the project and enter following

import turtle

class Point(object):

  def __init__(self, x, y, color):

    self.x = x

    self.y = y

    self.color = color


  def draw(self):

    turtle.penup()

    turtle.goto(self.x, self.y)

    turtle.pendown()

    turtle.color(self.color)

    turtle.setheading(0)

    self.draw_action()



  def draw_action(self):

    turtle.dot()


The Box Subclass : In your solution create a new class called Box that inherits from PointNow create an __init__ method that has parameters; self, x1, y1, width, height, color.  Since we are inherited from point, we can have the super class setup our our instance by calling super().__init__(x1, y1, color). After that in the init you want to set the width and height for the self instance.  Test your new class in the shell.  Make sure you can access the attributes for the class.

You’ll see we didn’t have to repeat the actions of setting the attributes for x, y and color since we inherited from Point and called its init.Now create a draw_action method for how to draw the box.def draw_action(self):

Remember to draw the box, the turtle will already be heading to the right.  So you should move forward by the width for the instance, turn right by 90 degrees, then move forward by the height, turn right by 90 degrees again, draw a line for the width, turn right again and draw a line for the length of the height.Run the module and test creating a box object and calling the draw method. We didn’t create a draw() method for our object.  When we call draw() it can’t find draw in our box class, so it checks for draw in our super class ( point ).  It calls draw in the super class which draws our specific draw_action method in Box.  Again, the super class did some ofthe work setting our turtle object up to draw consistently and all we had to do in draw_action was to draw the box.

Create BoxFilled class : Create another class in the solution called BoxFilled that inherits from Box.  Then create an init method that takes x1, y1, width, height, color and fillcolor as parameters.Call super().__init__() method.  Remember we are inheriting from Box this time so pass it the values that Box needs to be instantiated.  (we don't’ have to pass self to the super init) Then set the attribute for fill color in the init. Test your class in the shell.

Creating a Circle class : Create a Circle class that inherits from the Point class.  The init parameters will be x1, y1, radius and color.  Make sure you call the init for the super class. You’ll have to save the radius.In the draw_action called turtle.circle() and pass it the radius to draw a circle.

Creating a CircleFilled class : Create a CircleFilledclass that inherits from the Circle class.  The init parameters will be x1, y1, radius, color and fill color.  Use the same tactics we learned from earlier to only save the new fill color in the instance and test your results.In the draw action, you should call the Circle draw_action method like we did with BoxFilled, but call fillcolor, begin_fill first and then end_fill afterwards.



**SOURCE CODE** 

![](https://github.com/maktcr/CS101L/blob/main/Assignment_12/Screenshots/Screen%20Shot%202021-12-06%20at%203.12.12%20AM.png)
![](https://github.com/maktcr/CS101L/blob/main/Assignment_12/Screenshots/Screen%20Shot%202021-12-06%20at%203.12.26%20AM.png)

**OUTPUT**

![](https://github.com/maktcr/CS101L/blob/main/Assignment_12/Screenshots/Screen%20Shot%202021-12-06%20at%203.12.56%20AM.png)

*the circle is filled, the window just closes so quickly I cannot capture a screenshot of it.
