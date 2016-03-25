**My terminal doesn't give an error but goes back to the folder again!**

_(For example: sadusko@SaduskoPC:~/Desktop/RocketTutorial/Scripts$ )_

This is an error that made me confused as well, you might have another instance running the same port.
I will try to find something so that Rocket also has console logs on Terminal when closing etc.

***

**Whenever I insert a command it doesn't show in the console!**

Same as above, Rocket on Linux doesn't show all errors or logs, for example with say. It actually works though.


***

**RocketLauncher not found.**

This is due to RocketLauncher.exe not being in the "unturned" folder.

***

**No permission when launching ./start.sh or ./update.sh**

You will need to give yourself permissions through the terminal

> chmod +x update.sh

> chmod +x start.sh

***

**Can't launch after update!**

Unturned has been changed up. There should be a Unturned_Headless_Data folder in your Unturned directory now which is where it runs the server. You should download the Rocket files and place them inside the Managed folder there.

***

**Are you root?**

Start your commands with "sudo". This will give you administrator privileges on Linux.

***

That's all for now, if you could not find the solution here you can go to [issues](https://github.com/RocketMod/Rocket/issues) and make sure you say that you're using Linux.

