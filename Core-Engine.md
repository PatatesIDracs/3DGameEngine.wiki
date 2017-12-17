# **Core Engine**
In this section you will find a brief explanation of the core of the engine and how to use it, the core features all are implemented from the Assigment_2.x releases onwards. If you want to see the code and how it is done we strongly recommend to download the lastest version since there will be bugfixes or improvements on the implementation.

## Basic UI Layout
To create or UI we have used [ImGui](https://github.com/ocornut/imgui) libraries, and based ourselves on the Unity engine layout to organize the difernt windows, below you will find a brief explanation of what every window does.

      
      
#### Main menu: 
Here you will find diferent menus that will allow you to enable and disbale other windows, also in the file submenu you can Save and Load scenes, reset to te default scene and exit the app. In the Help submenu you will find info about the team, and also some links to diferent parts to of the github, such as this wiki.


#### Console/Assets window
In this hsared window at the bottom of the screen you can find a debug console that may help you see what's happening inside the engine and an assets window will allow you to load meshes scenes or prefabs. 

In the assets window will be displayed a list of all the files that the engine can load, to load a file click on it so select it and the click on the Load button at the bottom-right of the window. You will know which file is selected since its name will show in the textbox next to the load button.

The console window will display different messages explaing what the engine is doing internaly, mostly it will display errors. When loading a file there might appear a lot of WARNING messages, don't worry this is perfectly normal during the loading process, but take care when it happens when you are using the edition tools since it shouldn't.

#### Hierarchy 
The hierachy window will show all the GameObjects in the current scene with a Tree node notation. The GameObjects can be selected clicking on its name, the also can be expanding by clicking at the arrow next to the name to see the childs.

#### Properties 
The properties window will show the details of the currently selected GameObject, if there is no GameObject selected it will be empty.   
Here you can modify it's name and also look at the components it has, add some components or modify the ones that it already has.


#### Play and pause buttons
This small group of buttons at the top of the screen manage the Game mode and Editor mode. When the PLay button is green it means that tha GameMode is activated and the display will change to the camera component that has activated their main camera state, also all other UI elements will disappear.    
By clicking at the clock button the update time of the game mode will show, until the Assigment_3.x release this function is irrelevant since there are now elements that use the update time of the game.


#### Configuration 
This window will allow you the change the basic configuration of the diferent elements in the engine.   
All the submenus are automaticly generated from the code but only a few of them have configuration options, currently you can manage the configuration of the Render, Window and the general Application, also in the Hardware and software tab you will find information about your current hardware and the libraries used in this Engine.


## Loading files



## GameObject edition


## Basic components






