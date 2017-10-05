> **Important: The examples in here may be outdated, feel free to help us keep them up to date, you can simply edit them if you are logged in on GitHub. To see working examples of commands, configurations, and MySQL connections check the source code of the plugins on https://rocketmod.net/plugins**

***

This page will teach you all you need to know to get started with plugin development for Rocket in Unturned.
First off we need to start with some basic requirements.

### Development Requirements
Most importantly you will need a place to write your code. If you already have a C# IDE, you can skip this step. Microsoft VS Community is free, and a great tool to use if you are just getting started with C# and .NET development. You can get it [here](http://www.visualstudio.com/products/visual-studio-community-vs).

Next, you need to get a hold of the Rocket API. This is your way of interacting with Unturned without making major changes to the code. You can get it [here](https://rocketmod.net/downloads/).

Brilliant! Now that you have all the required components its time to get started with actual plugin development!

### Setting Up Your Project

Alright! Time to get down to business. This tutorial will be written for VS17 but should be easy enough to follow along with if you are using another IDE.

When you open VS you should be met by this screen:

<a href="https://cdn.discordapp.com/attachments/304246276147642379/365484042302390282/unknown.png" target="_blank"><img src="https://cdn.discordapp.com/attachments/304246276147642379/365484042302390282/unknown.png" border="0" alt="- Image -"></a>

Now the next thing you want to do is create a new project.  Go to File -> New -> Project... (or Ctrl+Shift+N).  Make sure you select a Class Library (.NET Framework) and that the target framework is .NET Framework 3.5 as that will create a .dll file that will run correctly with Unturned and Rocket.  Edit the name for what your project will be and click okay.  For this, I named it, "sample".

<a href="https://cdn.discordapp.com/attachments/304246276147642379/365484594847285250/unknown.png" target="_blank"><img src="https://cdn.discordapp.com/attachments/304246276147642379/365484594847285250/unknown.png" border="0" alt="- Image -"></a>

Now you should have this screen.

<a href="https://cdn.discordapp.com/attachments/304246276147642379/365485230586331136/unknown.png" target="_blank"><img src="https://cdn.discordapp.com/attachments/304246276147642379/365485230586331136/unknown.png" border="0" alt="- Image -"></a>

Make sure you have the Solution Explorer open as this is the easiest way to add references.  If you don't have it open, go to View and click on Solution Explorer.  Then right click on References in it and click Add Reference.

Now, this picture shows the references when added.  You will need to browse to go select the files that you need to reference.  Do this for each file.  VS will then remember what you added before and you can easily select them again, which is what this shows.
You will need the following files from the [latest Rocket release](https://rocketmod.net/downloads/):
* Rocket.API.dll 
* Rocket.Core.dll 
* Rocket.Unturned.dll 

And the following files from your own Unturned Installation (found at Unturned\Unturned_Data\Managed):
* Assembly-CSharp.dll
* ASsembly-CSharp-firstpass.dll
* UnityEngine.dll

<a href="https://cdn.discordapp.com/attachments/304246276147642379/365528361239445515/unknown.png" target="_blank"><img src="https://cdn.discordapp.com/attachments/304246276147642379/365528361239445515/unknown.png" border="0" alt="- Image -"></a>

Once all 6 are added and are checked, click Ok.

Now you are ready to start making your plugin!  Just make sure to reference the code needed in the using at the top of the file.  You'll see in this picture that I have included all the files for demonstration and started the code towards making a simple plugin that prints a message when it loads and when it unloads.

<a href="https://cdn.discordapp.com/attachments/304246276147642379/365528702697603083/unknown.png" target="_blank"><img src="https://cdn.discordapp.com/attachments/304246276147642379/365528702697603083/unknown.png" border="0" alt="- Image -"></a>