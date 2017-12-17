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


## Loading and Importing files
The engine can load and import difrent files in its own format, currently the engine can only import .fbx, and .obj, files as meshes (it will not import elements that aren't meshes whit this files), and .png and .tga as textures.    
In case the .fbx or .obj files uses some textures the engine will try to find them in the same directory as the .fbx file, if they are found the engine will import them as well.    

Below there a quick list of the formats that the engine uses: 
 * .jope - For complete scenes, the ones that the player save whit the engine.
 * .pjope - Prefabs, used for imported .fbx or obj.
 * .mjope - Meshes, one is created for evey mesh inside the .fbx or .obj file.
 * .dds   - Used as default format for imported textures.


## GameObject edition
To edit a GameObject you must first select it, to do so you cna either click on it's name in the hierachy window or click on it's mesh(if it has one) on the screen.    
When the object is selected a basic [Guizmo](https://github.com/CedricGuillemet/ImGuizmo) will appear to allow you to edit the GameObject transform, use the keys below to change which element of the transform you will modify.

 * [W] - Position
 * [E] - Rotation
 * [R] - Scale

In the properties window you can also modify the values of it's components.

## Basic components
Here you will find a list of the basic components, the ones present in the Assimgent_2.x releases and a brief description of them.

#### Transform
Basic component for all GameObjects, it's always loaded, it defines the position, rotation and scale of the GameObject.

#### Mesh (Geometry)
Mesh selector, this will select the mesh that it's atach to the GameObject. Note that this component alone will not render the Mesh.

#### Material (Texture)
This will be used by the MeshRenderer to dispay the texture on top of the mesh if this last one has texture coords.

#### MeshRenderer
Will search for a Geometry and Texture components in the GameObject and use them to render it in the world.

#### Camera 
Camera to render the scene in the game mode (activated with the play button on top), in editor mode a ghost camera will be used to render the scene (so we can see the game cameras).   
The camera has a Main camera checkbox, if it is checked it will mean that this is the camera that will be used  to redner in game mode, if no main camera is selected the ghost camera from the editor mode will be used as main camera.


