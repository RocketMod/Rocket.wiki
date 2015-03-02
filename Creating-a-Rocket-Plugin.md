This tutorial is going to assume that you have a working knowledge of C#.  I will try to explain why you set up a plugin in a specific way, but other than that I will not provide any explanations for things best explained by the C# documentation.

Now that you have your set up from my [Getting Started](https://github.com/RocketFoundation/Rocket/wiki/Getting-Started) and [Local Test Server](https://github.com/RocketFoundation/Rocket/wiki/Setting-Up-a-Local-Testing-Server) guides, you need to start making your plugin.

To start off with, let's do a simple command that when you type /hello it send Hello! to Chat.  Here is the starting code.

    using System;
    using Rocket.RocketAPI;
    using SDG;
    using UnityEngine;

    namespace Sample
    {
        public class CommandHello : Command 
        {
            public CommandHello()
            {
                
            }

            protected override void execute(SteamPlayerID playerid, string msg)
            {
                
            }
        }
    }
I have changed the name of the class to be CommandHello.  This will make it easier to know what this file is for just looking at the name.  Also change the name of the file to commandHello in your project as well.

    public class CommandHello : Command
This will make your class be a child of the Command class out of Unturned.  This is important as this is how it gets recognized as a command.

    public CommandHello()
This is your initialization of the command.  This has to be set to follow Unturned commands like so:

    public CommandHello()
    {
        this.commandName = "hello";
        this.commandHelp = "Says hello to global chat.";
        this.commandInfo = (string)this.commandName + " - " + (string)this.commandHelp;
    }
commandName is what you will use to call your command.  In this case, /hello.  commandInfo is shown if the game is asked to show the command help.

Now for the execute method.

    protected override void execute(SteamPlayerID playerid, string msg)
    {            
    }
The game will automatically pass the id of the caller to the method, which I have here to get as playerid.  It will also pass any arguments that were sent with the command as a string.  In this case we don't have any arguments, but we need a string variable there to prevent errors.

This is where you will do whatever you want your command to do.  For now, we are just going to send Hello! to chat.  Your page in total would now look like this:

    using System;
    using Rocket.RocketAPI;
    using SDG;
    using UnityEngine;

    namespace Sample
    {
        public class CommandHello : Command 
        {
            public CommandHello()
            {
                this.commandName = "hello";
                this.commandHelp = "Says hello to global chat.";
                this.commandInfo = (string)this.commandName + " - " + (string)this.commandHelp;
            }

            protected override void execute(SteamPlayerID playerid, string msg)
            {
                RocketChatManager.Say("Hello!", EChatMode.GLOBAL);
            }
        }
    }
The default of RocketChatManager.Say is EChatMode.GlOBAL, so you can just use:

    RocketChatManager.Say("Hello!");
However, if you could potentially have your plugin calling not just global (i.e chatting to the local area, caller's group, or caller), it is good practice to put the EChatMode in there so you know which line sends chat to where at a glance.  If you are only ever going to call to global, then you can leave it out for neater code.

At this point you can build your plugin and put the dll file into the Rocket/Plugins folder and the command will be available in game.

So that is just a simple plugin that let's you do a very simple command.  Obviously your command can do a lot more than just output to chat, but the setup here will stay the same.  For the next part, I will show how to have your plugin check for updates every game update and then do something.

[Forward to Part 2](https://github.com/RocketFoundation/Rocket/wiki/Creating-a-Rocket-Plugin-Part-2)