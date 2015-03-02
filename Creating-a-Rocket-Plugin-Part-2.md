Well you created a command, but now you want your plugin to do or check for something every game update.  This allows you to have your code run on a timer.  Here is the basic setup below.

    using System;
    using Rocket.RocketAPI;
    using SDG;
    using UnityEngine;

    namespace sample
    {
        public class Sample : RocketPlugin<RocketConfiguration>
        {
            private DateTime lastCalled = DateTime.Now;

            public Sample()
            {
                return;
            }
            protected override void Load()
            {

            }
            public void FixedUpdate()
            {
            }
        }
    }
I have left the class name the same as the namespace as this will be the main start of the plugin.  The class extends RocketPlugin<RocketConfiguration>.  You will also notice I included a property to hold a date.  The main things to notice are the methods.  None of these methods are required, but each are useful.
* Sample() is the initialize method of the sample class.
* Load() is run after start by Rocket but still at initial load of the plugin
* FixedUpdate() is called every game update

Each of these methods you can still use yourself and override the default from RocketPlugin or leave out completely if you don't need it.  The most important one for this plugin is FixedUpdate.

    public void FixedUpdate()
    {
    if (Loaded)
    this.checkChat();
    }
Just going to have the update run a method every update call.  It is important that you check the Loaded property (no this in it as it is a static inherited property) to make sure that the plugin has fully loaded before you do anything.  Now to add that method checkChat.

    private void checkChat()
    {
        DateTime current = DateTime.Now;
        if ((current - this.lastCalled).TotalSeconds > 60)
        {
            sendChat();
            this.lastCalled = DateTime.Now;
        }
    }
For simplicity all it is going to do is check if the last time the property lastCalled was over a minute ago.  If it is, it will call SendChat and reset the property time.

    public static void SendChat()
    {
        RocketChatManager.Say("Hello!");
    }
All this does is what our command did, but now on a timer.  The method has been set static, so that you can now call the function from your command.  So the total plugin code would look like this.  All methods that did nothing have been removed.

sample.cs

    using System;
    using Rocket.RocketAPI;
    using SDG;
    using UnityEngine;

    namespace sample
    {
        public class Sample : RocketPlugin<RocketConfiguration>
        {
            private DateTime lastCalled = DateTime.Now;

            public Sample()
            {
                return;
            }
            private void checkChat()
            {
                DateTime current = DateTime.Now;
                if ((current - this.lastCalled).TotalSeconds > 60)
                {
                    sendChat();
                    this.lastCalled = DateTime.Now;
                }
            }
            public static void SendChat()
            {
                RocketChatManager.Say("Hello!");
            }
            public void FixedUpdate()
            {
                if (Loaded)
                this.checkChat();
            }
        }
    }

commandHello.cs

    using System;
    using Rocket.RocketAPI;
    using SDG;
    using UnityEngine;

    namespace sample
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
                Sample.SendChat();
            }
        }
    }

Now you have a plugin that will spam the global chat every minute with Hello! and also allow you to use the command /hello.  In the next part I will introduce a configuration so you can add a configuration file to your plugin for admins to configure to their needs.

[Back to Part 1](https://github.com/RocketFoundation/Rocket/wiki/Creating-a-Rocket-Plugin)  [Forward to Part 3](https://github.com/RocketFoundation/Rocket/wiki/Creating-a-Rocket-Plugin-Part-3)