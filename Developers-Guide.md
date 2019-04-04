# Introduction
Doddy's World is built using a set of key fundamental systems that differ quite drastically from what many Unity projects may use, so it is important to get to grips with these concepts before anything else. In this page, I will go through the fundamental backbone of the project.

# Multiplayer Environment
The main challenge in developing a multiplayer game is the inevitable difficulty in quickly testing server-client relationships. Doddy's World combats this by having both the server and client within the same unity project, and at runtime, is capable of hosting both within a single instance of the game. This means that testing can be done as if it were a singleplayer game! This is achieved through the use of _SceneInstance_ 's, which are outlined bellow.

### Scene Instances
A _SceneInstance_ is a whole scene within a scene. Typically, a build of the game will only ever have one instance within a scene, but in development there will almost always be both a "client" and "server" instance within a scene. These instances will home all gameObjects associated with that virtual build, so it is possible to simulate two separate game instances. The project is set up to prevent Scene Instances from being able to interact in anyway other than over the network, so a rigorous effort must always be made to keep it this way! 
_SceneInstance_'s are responsible for delegating jobs, such as spawning objects, initializing the game, keeping track of key variables, debugging and more. While there are many managers in the game, most of them are only ever accessed by the instance.
If a _SceneInstance_ is initialized as "Headless", it will not house a _playerManager_ and as such ignore anything to do with player input, cameras and ui. Servers make use of this, but in the future headless clients may also be implemented. 
To select the build type, click on the "Build Type" tab up top and select which instance you wish the build to contain. 

### Libraries (gameObjects)
Libraries are universal, and as such don't need to be duplicated by sceneInstances. They are mostly designed to hold key bits of scenario data, but can also house static methods to do with their respective field. For example, the _PhysicsLibrary_ houses the method GetWorldMass(radius, density) which calculates the mass of a given world.

# Project Libraries
While a great effort is being made to keep things organic, the old expression "don't reinvent the wheel" is very relevant here! A few key libraries have been chosen to speed production and prevent time being spent on things that have already been perfected elsewhere. 

### Lidgren
I have chosen the network tool [Lidgren](https://github.com/lidgren/lidgren-network-gen3) to act as the network library. It is a powerful yet simple tool that is easy to understand and work with, so shouldn't need much explaining!

### Iron-python in Unity
Right off the bat, the aim has always been to give the player more control than they know what to do with. This starts by providing a modding language that can easily be accessed ingame, and applied to everything from custom keybinds to vehicle systems. Python has been chosen as this language, as it is both easy learn, and easy to compile at runtime. [Iron-Python2](https://github.com/IronLanguages/ironpython2) is the .Net version of Python that is incredibly versatile and can seamlessly integrate with C#. When compiling, you can choose what namespaces to expose to the code, allowing for very controlled access to key game methods and variables. 

### Unifish
[Unifish](https://github.com/fishykins/Unifish) is my own personal library, containing a few useful bits and bobs that are not specific to just this project. I make extensive use of the custom dataTypes and Grid3D class, as well as mesh manipulation tools. 

### UMA 2 (HDRP)
[UMA](https://github.com/umasteeringgroup/UMA) is a very popular human library, initially designed to make custom humans easy to implement at a low cost. This version was branched from the high-def version, and has subsequently been modified to work within the context of Doddys world. It is a powerful tool, but takes some getting used to so if you need to work with this module, go check out its wiki page. 

### Planetary Terrain
This is a placeholder asset from the store, and will not be featured for much longer. That being said, it is a useful tool for testing purposes, and contains some excellent examples as to how to use GPU for mass computation, amongst other things. I would kindly ask on the developers behalf that you do not use this for any other projects as it is a paid asset, and in my opinion well worth the ~$30 asked. 

