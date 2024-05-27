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