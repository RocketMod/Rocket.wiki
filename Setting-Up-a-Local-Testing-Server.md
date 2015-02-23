# Setting up a Local Test Server

Now that you have started on your plugin, or are ready to start testing your code, you need some way to test it.  The easiest way is to create a server on the same computer you develop on (and probably play on).

**_Before you do anything, make a backup!  You don't necessarily have to backup your entire computer, but at least your development plugin files and the Unturned game code._**

First, make sure that your copy of Unturned is set for 3.0 and updated to the latest version. Make sure you have the latest version of Rocket.

Go to the directory just before Unturned. For Windows it should be C:\Program Files (x86)\Steam\steamapps\common or something similar. Now make a copy of the Unturned folder and paste it back in the common folder.  Rename it to something like UnturnedServer. Go into your UnturnedServer folder and create a shortcut from Unturned.exe.  Change the target to: `"C:\Program Files (x86)\Steam\steamapps\common\UnturnedServer\Unturned.exe" -nographics -batchmode +lanserver/testserver` You can name the server whatever you want, but you have to make it a lanserver.  (If you open the server to the internet by doing secureserver and then try to connect with it from the same account/computer, Steam will see that you are running the game twice under the same Steam account and will VAC ban you as a cheater.)

Now run your server through the shortcut.  Unturned will create all of the server files.  Once it is done loading, shut it down. (Type shutdown in the console.) Now go back into your UnturnedServer folder and install Rocket via the install guide above.  Run your server again.  This will setup Rocket and all of its files.  Shut it down.  Install any plugins you want to install to test your plugin alongside.  (Always best to check against plugins that are popular to avoid any conflicts.)  Run again just to make sure there are no errors with the plugins that were installed and allows them to create their config files if they do so.  Then shut it down.  Edit the server commands.dat if you want to change the map to something other than the default.  It will be in UnturnedServer\Servers\testserver\Server.

_**If everything is working good, make another backup!  This backup is important if code gets corrupted, you can delete the entire server and come back to this state.**_

Now you are ready to start testing your plugin by copying your plugin files to the Rocket/plugins directory of your local server.  When you want to test, just run the Server, open your regular Unturned, and connect to your server by going to LAN servers.

NOTE:  If Unturned updates, you'll need to update your client side and then copy the files over to your local server to update your server.  It will not update automatically.  Make sure you update Rocket too.