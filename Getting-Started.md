> **Important: The examples in here may be outdated, feel free to help us keeping them up to date, you can simply edit them if you are logged in in GitHub. To see working examples of commands, configurations, and MySQL connections check the source code of my plugins on https://github.com/RocketModPlugins**

***

This page will teach you all you need to know to get started with plugin development for Rocket in Unturned.
First off we need to start with some basic requirements.

### Development Requirements
Most importantly you will need a place to write your code. If you already have a C# IDE, you can skip this step. Microsoft VS C 2015 is free, and a great tool to use if you are just getting started with C# and .NET development. You can get it [here](http://www.visualstudio.com/products/visual-studio-community-vs).

Next, you need to get a hold of the Rocket API. This is your way of interacting with Unturned without making major changes to the code. You can get it [here](https://rocketmod.net/get-rocket).

Brilliant! Now that you have all the required components its time to get started with actual plugin development!

### Setting Up Your Project

Alright! Time to get down to business. This tutorial will be written for VS13, but should be easy enough to follow along with if you are using another IDE.

When you open VS13 you should be met by this screen:

<a href="http://tinypic.com?ref=1f71tw" target="_blank"><img src="http://i62.tinypic.com/1f71tw.jpg" border="0" alt="Image and video hosting by TinyPic"></a>

Now the next thing you want to do is create a new project.  Go to File -> New Project.  Make sure you select a Class Project as that will create a .dll file.  Edit the name for what your project will be and click okay.  For this, I named it, "sample".

<a href="http://tinypic.com?ref=2hns2ly" target="_blank"><img src="http://i59.tinypic.com/2hns2ly.png" border="0" alt="Image and video hosting by TinyPic"></a>

Now you should have this screen.

<a href="http://tinypic.com?ref=9t1ils" target="_blank"><img src="http://i57.tinypic.com/9t1ils.png" border="0" alt="Image and video hosting by TinyPic"></a>

Make sure you have the Solution Explorer open as this is the easiest way to add references.  If you don't have it open, go to View and click on Solution Explorer.  Then right click on References in it and click Add Reference.

Now this picture shows that I have already added references before.  You will need to browse to go select the files that you need to reference.  Do this for each file.  VS will then remember what you added before and you can easily select them again, which is what this shows.
You will need the following files from the [latest Rocket release](https://rocketmod.net/get-rocket/):
* Assembly-CSharp.dll
* UnityEngine.dll
* Rocket.API.dll 
* Rocket.Core.dll 
* Rocket.Unturned.dll 

<a href="http://tinypic.com?ref=6zvabm" target="_blank"><img src="http://i57.tinypic.com/6zvabm.png" border="0" alt="Image and video hosting by TinyPic"></a>

Once all 4 are added and are checked, click Ok.  (Yes some of these don't reference the Downloads folder and one does.  This development setup has a server set up with Rocket for testing so I reference those directly.  That is another article.)

Now you are ready to start making your plugin!  Just make sure to reference the code needed in the using at the top of the file.  You'll see in this picture that I have included all the files for demonstration and started the code towards making a new command.

<a href="http://tinypic.com?ref=21jw4tk" target="_blank"><img src="http://i61.tinypic.com/21jw4tk.png" border="0" alt="Image and video hosting by TinyPic"></a>