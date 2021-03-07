# Client Compilation
The client is written in Unity, a game engine which simplifies many actions in our game such as managing sprites on a screen and animating objects. While this proved useful for our project, it also makes compilation a very manual process, because Unity's CI/CD pipeline is a paid service and we are using the free version of the software. 

To compile the client, you must first install the correct version of Unity: LTS Release 2019.4.18f1. This is most easily done by installing [Unity Hub](https://unity3d.com/get-unity/download), a manager for multiple version installations of Unity, then finding the corresponding release version [in this list of Unity Versions](https://unity3d.com/unity/qa/lts-releases). 

First, clone this repo onto your machine. 

Once installed, within Unity Hub, press 'Add' and select the folder 13/client/CS130_Team13/ as the source folder for the project.

Now, you can open the project in Unity by selecting it in the Unity Hub menu. 

One you have opened the project in Unity, you should see the project files open in your Unity editor.

To compile, select File -> Build Settings, select Scenes/MarkWorkspace, choose 'PC, Mac, & Linux Standalone' as your build platform, then press Build. 