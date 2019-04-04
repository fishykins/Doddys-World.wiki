# Developers Guide
## Introduction
Doddy's World is built using a set of key fundamental systems that differ quite drastically from what many Unity projects may use, so it is important to get to grips with these concepts before anything else. In this page, I will go through the fundamental backbone of the project.

## Multiplayer Environment
The main challenge in developing a multiplayer game is the inevitable difficulty in quickly testing server-client relationships. Doddy's World combats this by having both the server and client within the same unity project, and at runtime, is capable of hosting both within a single instance of the game. This means that testing can be done as if it were a singleplayer game! This is achieved through the use of _SceneInstance_ 's, which are outlined bellow.

### Scene Instances
A _SceneInstance_ is a whole scene within a scene. Typically, a build of the game will only ever have one instance within a scene, but in development there will almost always be both a "client" and "server" instance within a scene. These instances will home all gameObjects associated with that virtual build, so it is possible to simulate two separate game instances. The project is set up to prevent Scene Instances from being able to interact in anyway other than over the network, so a rigorous effort must always be made to keep it this way! 
_SceneInstance_'s are responsible for delegating jobs, such as spawning objects, initializing the game, keeping track of key variables, debugging and more. While there are many managers in the game, most of them are only ever accessed by the instance.
If a _SceneInstance_ is initialized as "Headless", it will not house a _playerManager_ and as such ignore anything to do with player input, cameras and ui. Servers make use of this, but in the future headless clients may also be implemented. 

### Lidgren
I have chosen the network tool [Lidgren](https://github.com/lidgren/lidgren-network-gen3) to act as the network library. It is a powerful yet simple tool that is easy to understand and work with, so shouldn't need much explaining!

### Libraries
Libraries are universal, and as such don't need to be duplicated by sceneInstances. They are mostly designed to hold key bits of scenario data, but can also house static methods to do with their respective field. For example, the _PhysicsLibrary_ houses the method GetWorldMass(radius, density) which calculates the mass of a given world.

