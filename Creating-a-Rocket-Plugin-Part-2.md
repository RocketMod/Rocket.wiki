Well you created a command, but now you want your plugin to do or check for something every game update.  A game update is called every second.  This allows you to have your code run on a timer.  Here is the basic setup below.

    using System;
    using Rocket.RocketAPI;
    using SDG;
    using UnityEngine;

    namespace sample
    {
        internal class sample : RocketPlugin
        {
            private DateTime lastCalled = DateTime.Now;

            public sample() : base()
            {
                return;
            }
            public void Start()
            {
            }
            protected virtual void Load()
            {

            }
            public void Update()
            {
            }
        }
    }
I have left the class name the same as the namespace as this will be the main start of the plugin.  The class extends RocketPlugin and is set to internal.  (internal is not required)  You will also notice I included a property to hold a date.  The main things to notice are the methods.  None of these methods are required, but each are useful.
* sample() is the initialize method of the sample class and is sending it back to base class.
* Start() is where you can put code to run when the plugin is first started, by default just calls Load()
* Load() is run after start but still at initial load
* Update() is called every game update which is every second

Each of these methods you can still use yourself and override the default from RocketPlugin or leave out completely if you don't need it.  The most important one for this plugin is Update.

    public void Update()
    {
    this.checkChat();
    }
Just going to have the update run a method every second.  Now to add that method.

    private void checkChat()
    {
        DateTime current = DateTime.Now;
        if ((current - this.lastCalled).TotalSeconds > 60)
        {
            sendChat();
            this.lastCalled = DateTime.Now;
        }
    }
For simplicity all it is going to do is check if the last time the property lastCalled was over a minute ago.  If it is, it will call sendChat and reset the property time.

    public static void sendChat()
    {
        RocketChatManager.Say("Hello!", EChatMode.GLOBAL);
    }
All this does is what our command did, but now on a timer.  The method has been set static, so that you can now call the function from your command.  So the total plugin code would look like this.  All methods that did nothing have been removed.

sample.cs

    using System;
    using Rocket.RocketAPI;
    using SDG;
    using UnityEngine;

    namespace sample
    {
        internal class sample : RocketPlugin
        {
            public DateTime lastCalled = DateTime.Now;

            public sample()
                : base()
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
            public static void sendChat()
            {
                RocketChatManager.Say("Hello!", EChatMode.GLOBAL);
            }
            public void Update()
            {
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
                sample.sendChat();
            }
        }
    }

Now you have a plugin that will spam the global chat every minute with Hello! and also allow you to use the command /hello.  In the next part I will introduce a configuration so you can add a configuration file to your plugin for admins to configure to their needs.