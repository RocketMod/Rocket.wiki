_In this guide i am listing the steps to debug the Rocket Unturned project, basically also every other assembly that runs in Rocket. Feel free to make this steps more userfriendly and remove this note, thanks ;) - fr34kyn01535_

### Prequesites:
* Visual Studio 2015 (https://www.visualstudio.com/en-us/downloads/download-visual-studio-vs.aspx)
* Visual Studio Tools for Unity (http://unityvs.com/)

### Preperation:

1. Download Unturned with SteamCMD and define a environment variable called **UNTURNED_HOME** pointing to the Unturned installation for your development environment (_C:\Users\fr34kyn01535\Desktop\Unturned_ in my case)

2. Clone the Rocket.Unturned repo with Visual Studio: https://github.com/RocketFoundation/Rocket.Unturned

### Steps:

1. Open the Rocket.Unturned project in Visual Studio

2. Update the Unturned 3 installation for your development environment and sync the Rocket.Unturned repo

3. Install Rocket using the libraries from Rocket.Unturned/lib/

4. Overwrite the Unturned main executable in your Unturned 3 folder with the one out of Rocket.Unturned/dev/

5. Now you are ready to go! Switch to the "Local" configuration, set a breakpoint at the portion you want to debug and compile the project

6. _The Rocket.Unturned does that automatically, if you want to debug your plugin make sure to enable generating debugging symbols & convert the pdb symbols to mdb symbols using the tool in Rocket.Unturned/dev/. The best way to do it is using a post build task in your project, see the Rocket.Unturned project for an example_

7. In Visual Studio, head to the menu and click Debugging -> Attach Unity Debugger, make sure to have this window open before you start the server to have Rocket waiting for you to attach

8. Boot up the server and wait for it to say "Waiting for debugger...", then attach to the WindowsPlayer Unity Instance

Thats it, now you can trigger breakpoints and step through your code.

### Additional Hints:
While the debugger is attached, you can make the extension break whenever a exception is thrown. To enable this feature head over to Extras -> Options -> Tools for Unity and enable Exception support.

Good luck with your plugins and have fun with Rocket!