###Introduction
Linux is great for running servers but to install a server it might be a pain in the ass to do for people that do not have the knowledge, for that reason I created this tutorial.

###Windows vs Linux
I've started out on Windows probably like everybody else did and I started noticing that my servers eventually increased in lag. This was because of many events. Linux however did NOT show these effects and actually to this day I have an good server with 3 servers on it without lag.
Amazing isn't it? Thats probably why you would want to switch to Linux as well!

***


**It is REALLY important that you read the whole page down before doing the commands, you might miss some essential information if you do not read the whole page.**

###Installing prerequisites
We firstly need to download some libraries in order for Unity 3D to work.
What we are going to do is:
Open up the console (CTRL + ALT + T) and type:
> apt-get install screen htop unzip

> apt-get install libmono2.0-cil monoruntime

> apt-get install Xorg xinit x11-common

> apt-get install libglu1-mesa libxcursor1 libxrandr2

> apt-get install libc6:i386 libgl1-mesa-glx:i386 libxcursor1:i386 libxrandr2:i386

If you get an error saying "are you root?" type "sudo" before "apt-get" (sudo apt-get install screen htop unzip (for example))

Else if you get an error that includes "Could not open" try "sudo apt-get update"

###Creating new user without sudo/root access
Insert these commands in the terminal (CTRL + ALT + T)

> sudo useradd -m -s /bin/bash -d /home/unturnedserver unturnedserver

> sudo passwd unturnedserver

You will be prompted to enter a new UNIX password. Make it a strong password.
Why? Because security.

###Installing Unturned
We are going to install Unturned through Rocket's files available for download [here](https://rocketmod.net/get-rocket) (Download the Linux one) and we are going to unzip it anywhere you like (I will unzip it into a folder named U and I will be using it in this tutorial).
Now what we're going to do is through the terminal once again.
We are going to type 
> cd

> cd ..

> sudo mkdir u

> cd u

Place the files there. (~Computer/home/unturnedserver/u)

For the update.sh we have to give ourself permissions to use it.
> cd scripts

> chmod +x update.sh

> chmod +x start.sh

**Important:** I recommend you to use an account that **has been used before** with SteamGuard or create an new account without SteamGuard on it as it **might** affect the installation.

Execute the following command to "update" Unturned on the machine.
> ./update.sh [steam username] [steam password]

It will start updating Unturned and it will try to get all the files. This might take some time.

When it's done downloading Unturned, go to the folder that has been created inside "Scripts" and go to ~/Unturned/Unturned_Data/Managed and paste all the assemblies(.dll) files inside.
```
Assembly-CSharp.dll, Rocket.API.dll, Rocket.Core.dll and Rocket.Unturned.dll

Hierarchy should look a little bit like this:
        ~/
            unturned/
                    ...
                    RocketLauncher.exe
                    Unturned_Data/
                                ...
                                 Managed/
                                        ...
                                        Assembly-CSharp.dll
                                        Rocket.API.dll
                                        Rocket.Core.dll
                                        Rocket.Unturned.dll
            steamcmd/


```

We still need to do a couple of steps, hang on!
As you might have noticed during extracting the rocket files, you would have seen a RocketLauncher.exe file.
Yes, this is an executable file and yes, your Unturned server needs it.

You place this file in your Unturned environment itself inside the Scripts folder.
Without this your server will probably not run and will not work.

###Starting your server!
Now for the last step, what you want to do is run this command:

> ./start [instance]

start.sh should start XServer and Steam if they're not running but I had "XServer: FAILED TO START" and it still worked.
Instance means the server folder, which is where your server will be located at. 
(In my case RocketTutorial so that would make my command "./start RocketTutorial").

Now the only few things you will have to do is edit your configurations files to your likings and you shall be graduated on creating your very own Linux Unturned server!


Check out the [[Fixing issues on Linux]] page if you have any other issues.