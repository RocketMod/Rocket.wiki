##Preparation
It is recommended that you start with a fresh install of Unturned 3 running the newest version of Rocket.
We strongly recommend you to use SteamCMD instead of a Steam client to install and update Unturned 3 on your servers to reduce load.
You can read more about SteamCMD in their [official Wiki](https://developer.valvesoftware.com/wiki/SteamCMD), an example on how to download & update would look like this:
```
steamcmd +login <username> <password> +force_install_dir ..\Unturned +app_update 304930 -beta preview -betapassword OPERATIONMAPLELEAF +exit
```
Once you have installed Unturned 3 backup the file 
```
Unturned\Unturned_Data\Managed\Assembly-CSharp.dll
```
**Note: If you install Rocket on your normal Unturned install you will not be able to play Unturned. This is why we strongly recommend that you use Steam CMD.**

##Download & Install
Download the latest Rocket from [here](https://ci.rocket.foundation/job/Rocket%20Release/lastStableBuild/artifact/RocketLoader/bin/Release/Rocket.zip) and unzip it into the folder Unturned_Data\Managed\. 

##Installation of additional Plugins
You can get additional plugins [here](https://rocket.foundation/all-plugins/). Place the plugins into the folder 
```
Servers\<Instance>\Rocket\Plugins
```
and any libraries under 

```
Servers\<Instance>\Rocket\Plugins\Libraries
```

##Configuration

###Plugins
You find the individual plugin configurations in the folders matching their name under 
```
Servers\<Instance>\Rocket\Plugins\<Plugin>
```

###[[Permissions]]
To add groups or add players to groups edit the file 
```
Servers\<Instance>\Rocket\Permissions.config
```

###[[Rocket Settings]]
To modify general Rocket settings you can edit the file
```
Servers\<Instance>\Rocket\Rocket.config
```