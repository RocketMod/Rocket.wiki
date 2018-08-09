# How to Create an Unturned Server on Linux
Hello! Today I am going to show you how you can create a Unturned Server on Linux powered by Rocketmod!

## Before we get Started:
I am going to assume that you already have a linux server with Ubuntu 16.04 LTS installed on it. If you are looking for a Linux server provider, OVH is the way to go. You will also need a SSH client to access your server. I personally like to use PuTTy.

## Step 1:
First, make sure your server is up to date. You can make sure its up to date by typing `sudo apt-get update`

## Step 2:
Install the following prerequisites:

`sudo dpkg --add-architecture i386`

`sudo apt-get update`

`sudo apt-get install build-essential gcc-multilib rpm libstdc++6:i386 libgcc1:i386 zlib1g:i386 libncurses5:i386`

`sudo apt-get install mono-complete`

`sudo apt-get install libc6:i386 libgl1-mesa-glx:i386 libxcursor1:i386 libxrandr2:i386`

## Step 3:
Create a separate steam user account for your server to run off of. Make sure to disable steam guard.

## Step 4:
Create a new Linux account for your server. (Please note that you can name the user whatever you want but I decided to go ahead and name it steam)

`adduser steam`

`usermod -aG sudo steam`

`su steam`

`cd ~/`

`mkdir ~/steamcmd && mkdir ~/unturned`

## Step 5:
Install SteamCMD.

`cd ~/steamcmd`

`wget https://steamcdn-a.akamaihd.net/client/installer/steamcmd_linux.tar.gz`

`tar xvf steamcmd_linux.tar.gz`

## Step 6
Install your Unturned server. Replace Your Username and Your Password with your Unturned Steam server account.

`chmod +x steamcmd.sh`

`./steamcmd.sh +@sSteamCmdForcePlatformBitness 32 +login "Your Username "Your Password" +force_install_dir ../unturned +app_update 304930 validate +exit`

It will take a bit to install. Be patient.

## Step 7
Install Rocketmod on the server. I like doing this through a FTP client like Filezilla.

First, download the latest version of RocketMod https://rocketmod.net/downloads (We are using Rocketmod 4)

Second, extract the contents of the downloaded zip.

Third, once you have installed FileZilla, connect to your Linux server using your linux account we created (for us that is steam). Navigate to the folder named `unturned` and open up the folder called `Modules`

Fourth, open up the Rocket folder you just extracted and navigate to Modules. Open up the Modules folder and upload the Rocket.Unturned module into your Modules folder located on your Linux Unturned server.

Fifth, navigate back to the main Unturned server folder on your Linux server. Then on your local computer navigate to the directory Scripts > Linux. Copy all of the files in there, which should include `README`, `RocketLauncher.exe`, `start.sh`, and `update.sh` and paste them into your main unturned directory.

Once done with that, run the following commands inside your unturned folder

`sudo chmod 755 start.sh`

`sudo chmod 755 update.sh`

Once you have completed that, go ahead and type in `tmux new -s "unturned server`. This will bring up a new screen that is empty. While in there, type `./start.sh <instance>` (Replace <instance> with for example RP or PVP). Your unturned server will boot up and everything will be working

# After Setup
Once you have finished setting up your Linux server, you can go ahead and install plugins and customize your server! You can close your server console window if you are done with everything. If you want to access your server once your done, here is how to.

First, open up your SSH client and connect to your Unturned server using your linux server account that we created (ours is called steam)

Second, type in `cd unturned`

Third, type in `tmux attach -t "unturned server"`

Once you have done that your server console will show up!

# Contact
If you need any help, feel free to contact Ascivv#4883 on discord. You can also find him on the RocketMod Discord. Have fun with your Unturned server!
