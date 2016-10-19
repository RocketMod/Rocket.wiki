> **Important: The examples in here may be outdated, feel free to help us keeping them up to date, you can simply edit them if you are logged in in GitHub.**

***
##Preparation
It is recommended that you start with a fresh install of Unturned 3 running the newest version of Rocket.
We strongly recommend that you use SteamCMD instead of a Steam client to install and update Unturned 3 on your servers to reduce the load.
**Note: Installing Rocket on your Steam client will make the game unplayable.**
You can read more about SteamCMD in their [official Wiki](https://developer.valvesoftware.com/wiki/SteamCMD). An example on how to download & update would look like this:
```
steamcmd +login <username> <password> +force_install_dir ..\Unturned +app_update 304930 +exit
```
> Note: To download the "Unturned" game server you must log in with a Steam account. 

Once you have installed Unturned 3 backup the files
```
Unturned\Unturned_Data\Managed\Assembly-CSharp.dll
Unturned\Unturned_Data\Managed\UnityEngine.dll
```

##Download & Install
Download the latest Rocket from [here](https://rocketmod.net/get-rocket) and unzip it into the folder `Unturned_Data\Managed\`.   
Start the Unturned 3 server because Rocket will create files and directories that you'll need.

##Installation of additional Plugins
You can get additional plugins [here](https://dev.rocketmod.net). Place the plugins and any libraries into the folder 
```
Servers\<Instance>\Rocket\Plugins
```
> Note: A Plugin creates a directory containing configuration file(s) when Rocket loads the plugin.   
> Note: Rocket can load plugins without restarting the server. Simply type `rocket load <Plugin>` in the CLI. 

##Configuration
> Note: Before you start configuring Rocket make sure that the Unturned configuration is working (Ports 27015-27018 forwarded, server name set...).

###Plugins
You find the individual plugin configurations in the folders matching their name under 
```
Servers\<Instance>\Rocket\Plugins\<Plugin>\<Plugin>.configuration.xml
```

###[[Permissions]]
To create groups or add players to groups edit the file 
```
Servers\<Instance>\Rocket\Permissions.configuration.xml
```

###[[Rocket Settings]]
To modify general Rocket settings you can edit the file
```
Servers\<Instance>\Rocket\Rocket.configuration.xml
```