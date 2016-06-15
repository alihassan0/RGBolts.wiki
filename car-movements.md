##### overview

in this tutorial we will talk about of how to implement a basic 2D top down car driving mechanic. the code is implemented using haxeflixel & nape. this tutorial asssumes 

##### the physical model 

so since a car is a physical entity I think it helps to examine the car model physics properties . The car is a one body. so now the question is .. **how does a car a move ?!!** 

in it's simplicity form .. a car has two main forces working on it the .. they are the `longitudinal` and `lateral forces`. the longitudinal force is the force acting in the in the direction of the car body while the lateral forces work allow the car to turn. for simplicity let's talk about these two forces separately.

###### longitudinal Force 
in real life cars move due to the power of their engines. engines move tires which moves the car forward due to the tire friction with the road. 

>Ftraction = u * Engineforce
