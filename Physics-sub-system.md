# Physics sub-system
In this section you will find a detailed explanation on what is and how to use the physics system in our engine. The physics system is implemented from the Assigment_3.x releases onward.


## Introduction
 The physics system consists of an implementation of the NVIDIA PhysX technology into our engine to create physics simulations in-game.      
We based our implementation on Unity physics system, to do so we have added a few new components to the GameObjects to use them in the physics simulation.     
To create a physic simulation in our engine you need to create a GameObject and add a few of the new components which are Collider, RigidBody and DistanceJoint, a detailed explanation can of how to use them can be find below, the simulation will only take place during the [game mode](https://github.com/PatatesIDracs/3DGameEngine/wiki/Core-Engine#play-and-pause-buttons), the physics system uses the game update time so modifying it will change the speed of the simulation (Slow motion physics!!!). 

## Physics Components

#### Collider


#### RigidBody  


#### Distance joint   


