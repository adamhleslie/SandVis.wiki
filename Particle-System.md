The basis of the entire project is the Particle System. In order to have full control over the physics and visuals, the built in [Unity Particle System](https://docs.unity3d.com/ScriptReference/ParticleSystem.html) was not used, and a custom one was made.

## Goals and Solutions
* Correct physics for point masses with force accumulation -> [Position Verlet](https://en.wikipedia.org/wiki/Verlet_integration#Verlet_integration_(without_velocities))
* Efficient particle generation -> [Object pooling](http://gameprogrammingpatterns.com/object-pool.html) with [free space bitmap](https://en.wikipedia.org/wiki/Free_space_bitmap)
* Multiple spawners at once and different types -> Generic Spawner class and framework for multiple in use

## Development Process and Challenges

## Current State