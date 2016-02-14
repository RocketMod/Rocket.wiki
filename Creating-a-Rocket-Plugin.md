> **Important: The examples in here may be outdated, feel free to help us keeping them up to date, you can simply edit them if you are logged in in GitHub. To see working examples of commands, configurations and MySQL connections check the source code of my plugins on https://github.com/BAMdevelopment**

***

This tutorial is going to assume that you have a working knowledge of C#.  I will try to explain why you set up a plugin in a specific way, but other than that I will not provide any explanations for things best explained by the C# documentation.

Now that you have your set up from my [Getting Started](https://github.com/RocketFoundation/Rocket/wiki/Getting-Started) and [Local Test Server](https://github.com/RocketFoundation/Rocket/wiki/Setting-Up-a-Local-Testing-Server) guides, you need to start making your plugin.

To start off with, let's make a simple command that sends "Hello!" to chat when you type /hello.  Here is the starting code.

    using System;
    using UnityEngine;
    using Rocket.API;
    using Rocket.Unturned.Player;
    using Rocket.Unturned;
    using Rocket.Unturned.Commands;
    using Rocket.Unturned.Chat;
    using System.Collections.Generic;

    namespace Sample
    {
        public class CommandHello : IRocketCommand
        {
            public AllowedCaller AllowedCaller
            {
                get { return AllowedCaller.Both; }
            }

            public string Name
            {
                get { return "hello"; }
            }

            public string Help
            {
                get { return "A sample command";}
            }
            
            public string Syntax
            {
                get { return "<player>";}
            }

            public List<string> Aliases
            {
                get { return new List<string>();}
            }

            public void Execute(IRocketPlayer caller, string[] command)
            {
                UnturnedChat.Say("Hello!");
            }
            
            public List<string> Permissions
            {
               get
               { 
                  return new List<string>
                  {
                      "myplugin.permission"
                  }
               }
            }
        }
    }
I have changed the name of the class to be CommandHello.  This will make it easier to know what this file is for just looking at the name.  Also change the name of the file to commandHello in your project as well.

    public class CommandHello : IRocketCommand
This will make your class implement the interface IRocketCommand.  This is important as this is how it gets recognized as a command.

    public AllowedCaller AllowedCaller
    {
        get { return AllowedCaller.Both; }
    }

    public string Name
    {
        get { return "hello"; }
    }

    public string Help
    {
        get { return "A sample command";}
    }

    public string Syntax
    {
        get { return "<player>";}
    }

    public List<string> Aliases
    {
        get { return new List<string>();}
    }

Name is what you will use to call your command.  In this case, /hello. Help is shown if the game is asked to show the command help.

Now for the execute method.

    public void Execute(IRocketPlayer caller, string[] command)
    {            
        UnturnedChat.Say("Hello!");
    }

The game will automatically pass the id of the caller to the method, which I have here to get as caller.  It will also pass any arguments that were sent with the command as a string. 

This is where you will do whatever you want your command to do.  For now, we are just going to send Hello! to chat. 

However, you could potentially have your plugin calling not just global (i.e chatting to the local area, caller's group, or caller), it is good practice to put the EChatMode in there so you know which line sends chat to where at a glance.  If you are only ever going to call to global, then you can leave it out for neater code.

At this point you can build your plugin and put the dll file into the Rocket/Plugins folder and the command will be available in game.

So that is just a simple plugin that let's you do a very simple command.  Obviously your command can do a lot more than just output to chat, but the setup here will stay the same.  For the next part, I will show how to have your plugin check for updates every game update and then do something.

[Forward to Part 2](https://github.com/RocketFoundation/Rocket/wiki/Creating-a-Rocket-Plugin-Part-2)