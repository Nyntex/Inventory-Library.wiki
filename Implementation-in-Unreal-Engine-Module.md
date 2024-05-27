## Adding files to the project
To implement the library into an Unreal Engine Project there are multiple ways to do it, but
I will go over implementing it into the game module that gets created when creating a new
project but you could also create a new module or even a plugin that implements it.
<br><br>

Before we add it as a dependency we should add it to the project. To do that we create a
new folder like in the C++ Project called "ThirdParty", in that Folder we place a folder with
the name of the library, in this case "InventoryLib", in that folder we create two new folders
called "Includes" and "Library". In the "Include" folder we can add the header files "Inventory.h" and "BaseItem.h" and in the "Library" folder we can add the "InventoryLib.lib" file.<br>
If the game will be made multi-platform you should consider either adding another folder for
each platform in the "Library" folder or appending something to the library name in order to
build with the correct library. 

## Linking the files with the Unreal Engine
With all these files added to the project we now have to tell the Unreal Engine that they exist.
Unreal uses it's own build tool therefore there is nothing in the project property page that
we need to change. Instead we have to open the projects "ProjectName.Build.cs" file, that's
where dependencies are defined and we have to add the location of the "InventoryLib.lib"
file and the folder of the header files to these includes. For this example I will only implement
the x64 version of the library and won't have any extra folders or appendices to my .lib file.
This is what the file will look like in the end with the parts we add highlighted in red:
<br> <br>
![Unreal Module Build file with library inclusion](https://github.com/Nyntex/Inventory-Library/assets/33361531/6c7dd43a-724f-4a8c-a70f-91aac7c7e3fe)
<br><br>
We first define the third party path so we can use it for our includes without having to define
it every time we use it. This is all it takes to include it in an Unreal Engine Module and you can
now include the header files in your game and access their functionality.

