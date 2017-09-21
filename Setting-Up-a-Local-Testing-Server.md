Now that you have started on your plugin, or are ready to start testing your code, you need some way to test it. The easiest way is to create a server on the same computer you develop on (and probably play on).

**_Before you do anything, make a backup! You don't necessarily have to backup your entire computer, but at least your development plugin files and the Unturned game code._**

First, make sure that your copy of Unturned is set for 3.0 and updated to the latest version. Make sure you have the latest version of Rocket as well, as things keep changing between each version.

Go to the directory where Unturned is located (for Windows it's by default `C:\Program Files (x86)\Steam\steamapps\common`). Now make a copy of the Unturned folder and paste it back in the common folder. Rename it to something like UnturnedServer.

Go into the newly created unturned folder and create a shortcut for Unturned.exe (visible name if extensions are hidden is Unturned).Edit the properties of the shortcut (right click the shortcut -> properties), and add at the end of the target field ` -nographics -batchmode +lanserver/testserver` (Example: `"C:\Program Files (x86)\Steam\steamapps\common\UnturnedServer\Unturned.exe" -nographics -batchmode +lanserver/testserver`).

Now run your server through the shortcut. Unturned will create all of the server files. Once it is done loading, shut it down (by typing `shutdown` in the console or closing the console window by pressing the big X button).

Now go back into your server folder and install Rocket via the install guide that can be found [here](https://github.com/RocketMod/Rocket/wiki/Installing-Rocket). Run your server again. This will set up Rocket and all of its files. Again, once the server has finished loading, shut it down.

Install any plugins you want to test your plugin alongside later on. (Always best to check against plugins that are popular to avoid any conflicts.) Start the server again just to make sure there are no errors with the plugins that were installed and allows them to create their config files if they do so. Yet again, once it's done loading, shut it down. Edit the server commands.dat if you want to change the map to something other than the default. It will be in UnturnedServer\Servers\testserver\Server.

If any issues occurred, troubleshoot them with [this guide](https://github.com/RocketMod/Rocket/wiki/Fixing-Issues).

_**If everything is working good, make another backup! This backup is important if code gets corrupted or any big issues occur, you can delete the entire server and come back to this working state.**_

Now you are ready to start testing your plugin by copying your plugin files to the Rocket/plugins directory of your local server. When you want to test, just run the Server, open your regular Unturned, and connect to your server by going to LAN servers.

NOTE: If Unturned updates, you'll need to update your client side and then copy the files over to your local server to update your server. It will not update automatically (it never does except for steam edition). Rocket doesn't require an update alongside Unturned, but it is recommended to keep the latest Rocket version.