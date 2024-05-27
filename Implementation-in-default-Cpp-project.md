To implement it you first should to make sure that you have what you need, if you want
additional debugging it would make sense to have the debug version in addition to the
release version of the library. The only thing that should change between these two is the
"InventoryLib.lib" file because it contains the code and link information for the header files
and the header files will be the same for both versions.<br><br>

For this exemplary implementation in a C++ project I will use my testing application which I
used to test the functionalities of the library.<br><br>

When implementing any library it's a good rule of thumb to create extra folders for includes.
In this case I would create a "ThirdParty" folder in the solution which then has a "Header", a
"Lib" and a "DLL" folder. If you don't use any DLLs like me you won't need that. These folders
are not needed but folder structure is always important when working in a production.<br>
Once these folders are created put the two header files into the "Header" folder and the
"InventoryLib.lib" file into the "Lib" folder. If you have a multi-platform project you should
consider adding more folders to the "Lib" folder, first for the configuration like debug or
release and then for the platform, this way you can ensure the files are at the correct
location and it will help implementing the library in the next steps because we will make use
of property macros. In the end it should look somewhat like that:<br><br>

![Folder structure after the setup for external libraries in the testing application](https://github.com/Nyntex/Inventory-Library/assets/33361531/2e78c457-7957-428d-9727-4ed9e4d9de2e)
<br><br>

