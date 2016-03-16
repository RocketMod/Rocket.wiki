###Introduction
I (Sadusko) have tested this out and it works like a charm, you do need some knowledge of Linux though.
Linux is great for running servers but to install a server it might be a pain in the ass to do for people that do not have the knowledge, for that reason I created this tutorial.

###Windows vs Linux
I've started out on Windows probably like everybody else did and I started noticing that my servers eventually increased in lag. This was because of many events. Linux however did NOT show these effects and actually to this day I have an good server with 3 servers on it without lag.
Amazing isn't it? Thats probably why you would want to switch to Linux as well!

***


**It is REALLY important that you read the whole page down before doing the commands, you might miss some essential information if you do not read the whole page.**
###Installing Unturned
We are going to install Unturned through Rocket's files available for download [here](https://rocketmod.net/get-rocket) (Download the Linux one) and we are going to unzip it anywhere you like (I will unzip it into the folder RocketTutorial on my desktop and I will be using it in this tutorial).
Now what we're going to do is through the terminal (CTRL + ALT + T).
We are going to type 
> cd Desktop/RocketTutorial/Scripts

> chmod +x update.sh

> chmod +x start.sh

For the update.sh we have to give ourself permissions to use it.
**Important:** I recommend you to use an account that **has been used before** with SteamGuard or create an new account without SteamGuard on it as it **might** affect the installation.

Execute the following command to "update" Unturned on the machine.
> ./update.sh [steam username] [steam password]

It will start updating Unturned and it will try to get all the files. This might take some time.

When it's done downloading Unturned, go to the folder that has been created inside "Scripts" and go to Unturned>Unturned_Data>Managed and paste all the Rocket dll files inside.
```
Assembly-CSharp.dll, Rocket.API.dll, Rocket.Core.dll and Rocket.Unturned.dll
```

We still need to do a couple of steps, hang on!
As you might have noticed during extracting the rocket files, you would have seen a RocketLauncher.exe file.
Yes, this is an executable file and yes, your Unturned server needs it.

You place this file in the directory "unturned" itself inside the Scripts folder.
Without this your server will probably not run and will not work.

Now for the last step, what you want to do is run this command:

> ./start [instance]

Instance means the server folder, which is where your server will be located at. 
(In my case RocketTutorial so that would make my command "./start RocketTutorial").

Now the only few things you will have to do is edit your configurations files to your likings and you shall be graduated on creating your very own Linux Unturned server!


I will create a FAQ inside of the Linux folder on the menu!