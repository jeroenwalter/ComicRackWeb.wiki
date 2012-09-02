This document describes briefly how you can develop for the BCR plugin.
It is far from complete, but it is a starting point for those wanting to help.

First of all, the BCR plugin consists of 2 main components:
* the plugin itself: web server written in C# providing access to the ComicRack database
* the web application: client side web application based on Sencha Touch 2

# The C# plugin
In order to build the plugin you need a C# IDE, like Visual Studio or SharpDevelop.
I use SharpDevelop 4.2, so currently the plugin's project files and settings are configured for SharpDevelop.

The plugin uses the .Net 4.0 framework. If you have 4.5 installed, take good care that you don't accidentally build against it, because this will lead to errors when running the plugin in ComicRack.

If you open the project in SharpDevelop, it will likely be missing the references to the ComicRack exe and dll files that contain the C# classes that are used by the plugin.
You must add those references manually via ShardDelevop. SharpDevelop will then copy the exe and dll files to the build output folder.

If you have a 64bit version of Windows, ComicRack.exe is set to 64bit. 
As SharpDevelop can only debug 32bit applications, you must change the ComicRack.exe file to 32bit.
Do this only for the version of the ComicRack.exe file that SharpDevelop has copied to the build output folder.
You can change the exe file to 32bit using the CorFlags.exe util from Microsoft.
http://msdn.microsoft.com/en-us/library/ms164699.aspx
After you've done this, make the ComicRack.exe file read-only, as SharpDevelop sometimes copies the original ComicRack.exe file back.


# The web application
If you want to make changes to the web application, you need the following:
* working knowledge of Sencha Touch 2 (http://www.sencha.com/), if you don't have this, follow the Sencha Touch 2 tutorials please.
* a text editor
* a running ComicRack with the BCR plugin started

Word of caution: 
Sencha Touch 2 is a JavaScript library. You'll find therefore very little pure HTML code in the web application. Sencha Touch 2 also has a steep learning curve, so following some tutorials and looking at example code is highly recommended.

Now, in order to make changes and test them while running ComicRack, you must make sure that the plugin can find the web application.
The plugin expects the web application in the folder <plugin install folder>\tablet 

If you're running the plugin under the debugger, this folder must be in the build output folder \Debug\tablet

Note that SharpDevelop does not copy the tablet folder to the build output folder (like it does with the original web interface).
Instead, on my machine I've created a NTFS junction from Debug\tablet to the main \tablet source code, so any changes I make in the code are automatically under version control.
I advise you to do the same.




