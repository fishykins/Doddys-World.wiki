# Developers Guide
## Introduction
Doddy's World is built using a set of key fundamental systems that differ quite drastically from what many Unity projects may use, so it is important to get to grips with these concepts before anything else. In this page, I will go through the fundamental backbone of the project.

## Multiplayer Environment
The main challenge in developing a multiplayer game is the inevitable difficulty in quickly testing server-client relationships. Doddy's World combats this by having both the server and client within the same unity project, and at runtime, is capable of hosting both within a single instance of the game. This means that testing can be done as if it were a singleplayer game! This is achieved through the use of _SceneInstance_ 's, which are outlined bellow.

### Scene Instances
A _SceneInstance_ is a whole scene within a scene. Typically, a build of the game will only ever have one instance within a scene, but in development there will almost always be both a "client" and "server" instance within a scene. These instances will home all gameObjects associated with that virtual build, so it is possible to simulate two separate game instances. The project is set up to prevent Scene Instances from being able to interact in anyway other than over the network, so a rigorous effort must always be made to keep it this way! 