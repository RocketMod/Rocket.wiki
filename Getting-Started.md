> **Important: The examples in here may be outdated, feel free to help us keep them up to date, you can simply edit them if you are logged in on GitHub. To see working examples of commands, configurations, and MySQL connections check the source code of the plugins on https://rocketmod.io/**

***

This page will teach you all you need to know to get started with plugin development for Rocket in Unturned.
First off we need to start with some basic requirements.

### Development Requirements
Most importantly you will need a place to write your code. If you already have a C# IDE, you can skip this step. Microsoft VS Community is free, and a great tool to use if you are just getting started with C# and .NET development. You can get it [here](https://visualstudio.microsoft.com/vs/community/).

Next, you need to get a hold of the Rocket API. This is your way of interacting with Unturned without making major changes to the code. You can get it [here](https://github.com/RocketMod/Rocket.Unturned/releases/latest) (Make sure to download RocketMod 4, not RocketMod 5).

Brilliant! Now that you have all the required components its time to get started with actual plugin development!

### Setting Up Your Project

Alright! Time to get down to business. This tutorial will be written for VS19 but should be easy enough to follow along with if you are using another IDE.

When you open VS you should be met by this screen:

![- Image -](https://cdn.discordapp.com/attachments/304246276147642379/645188763563327526/unknown.png)

Now the next thing you want to do is create a new project. To do so, click the `Create a new Project` button.
Next, find and select `Class Library (.NET Framework)` then click `Next`. Next give your project a reasonable name, chose a place to store the project in, and select the Framework `.NET Framework 4.6.1`.
For this tutorial, I named it, "Sample":

![- Image -](https://cdn.discordapp.com/attachments/304246276147642379/645189719616913422/unknown.png)

Now click `Create` and you should soon see the following:

![- Image -](https://cdn.discordapp.com/attachments/304246276147642379/645190121695608852/unknown.png)

Make sure you have the Solution Explorer open as this is the easiest way to add references.  If you don't have it open, go to `View` and click on `Solution Explorer`. When it's open, right click on `References` in the viewer and click `Add Reference`.

Now, this picture shows the references when added.  You will need to browse to go select the files that you need to reference.  Do this for each file.  VS will then remember what you added before and you can easily select them again, which is what this shows.
You will need the following files from the [latest RocketMod 4 release](https://github.com/RocketMod/Rocket.Unturned/releases/latest):
* Rocket.API.dll 
* Rocket.Core.dll 
* Rocket.Unturned.dll 

And the following files from your own Unturned Installation (found at `Unturned\Unturned_Data\Managed`):
* Assembly-CSharp.dll
* ASsembly-CSharp-firstpass.dll
* UnityEngine.CoreModule.dll
* UnityEngine.dll

![- Image -](https://cdn.discordapp.com/attachments/304246276147642379/645201484954468362/unknown.png)

Once all 7 are added and are checked, click Ok.

Now you are ready to start making your plugin!  Just make sure to reference the code needed in the using at the top of the file.  You'll see in this picture that I have included all the files for demonstration and started the code towards making a simple plugin that prints a message when it loads and when it unloads.

![- Image -](https://cdn.discordapp.com/attachments/304246276147642379/645202155900239892/unknown.png)