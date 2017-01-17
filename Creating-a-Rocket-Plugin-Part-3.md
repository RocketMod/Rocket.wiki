> **Important: The examples in here may be outdated, feel free to help us keeping them up to date, you can simply edit them if you are logged in in GitHub. To see working examples of commands, configurations, and MySQL connections check the source code of the plugins on the Rocket Mod Dev website here -> https://dev.rocketmod.net**

***

You have a command and now the main code for your plugin, but not everyone will want the message to say Hello! every minute.  A configuration is a good thing to have to let each server admin customize your plugin to their needs.  It is actually very simple in and of itself as Rocket does most of the work for you.  Start with:

    using Rocket.API;

    namespace Sample
    {
        public class SampleConfiguration : IRocketPluginConfiguration
        {
			
            public void LoadDefaults()
            {
            }
        }
    }

Now add some properties.  Admins might like to be able to turn your plugin off as well as customize the message sent and how often.  So add:

    public bool Enabled;
    public ushort SendInterval;
    public string SendMsg;

Now you need to set the default configuration so that if someone wants to use the default, no changes are necessary.  This default will also be saved to the config file when it is made on the first run after install.

    using Rocket.API;

    namespace Sample
    {
        public class SampleConfiguration : IRocketPluginConfiguration
        {
            public bool Enabled;
            public ushort SendInterval;
            public string SendMsg;

            public void LoadDefaults()
            {
                Enabled = true,
                SendInterval = 60,
                SendMsg = "Hello!"
            }
        }
    }

Now edit the main code to point to your config class instead the default config and run off the settings there.  As an example, your total plugin will now look like this.

SampleConfiguration.cs

    using Rocket.API;

    namespace Sample
    {
        public class SampleConfiguration : IRocketPluginConfiguration
        {
            public bool Enabled;
            public ushort SendInterval;
            public string SendMsg;

            public void LoadDefaults()
            {
                Enabled = true,
                SendInterval = 60,
                SendMsg = "Hello!"
            }
        }
    }

Sample.cs

    using System;
    using Rocket.API;
    using Rocket.Unturned.Plugins;
    using Rocket.Unturned;

    namespace Sample
    {
        public class Sample : RocketPlugin<SampleConfiguration>
        {
            private DateTime lastCalled = DateTime.Now;

            public static Sample Instance;

            private void checkChat()
            {
                if ((DateTime.Now - this.lastCalled).TotalSeconds > Instance.Configuration.Instance.SendInterval)
                {
                    SendChat();
                    this.lastCalled = DateTime.Now;
                }
            }

            Protected override void Load()
            {
                Instance = this;
            }

            public static void SendChat()
            {
                UnturnedChat.Say(Instance.Configuration.Instance.SendMsg);
            }

            public void FixedUpdate()
            {
                if (Instance.Configuration.Instance.Enabled)
                this.checkChat();
            }
        }
    }


CommandHello.cs

    using System;
    using UnityEngine;
    using Rocket.Unturned.Player;
    using Rocket.Unturned;
    using Rocket.Unturned.Commands;
    using System.Collections.Generic;

    namespace Sample
    {
        public class CommandHello : IRocketCommand
        {
            public AllowedCaller AllowedCaller
            {
                get { return AllowedCaller.Player; }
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
                Sample.SendChat();
            }
        }
    }

You will notice a few differences.

1. It is now derived from `RocketPlugin<SampleConfiguration>` instead of `RocketPlugin<RocketConfiguration>`.
2. Set the properties of the main plugin on the load of the plugin instead of on the line of the property being initialized.
3. Added into the check on the FixedUpdate to check the config on whether the plugin config Enabled is true
4. The message sent to chat and how often it is sent is now dependent on the config.

For those that know programming, this has been turned into a singleton instance.  This is so that you can always call the same instance of the configuration.

So there you have it.  A very simple, spam the chat with a message plugin for Rocket.  It has a command that can run it independent of the timer, it will run at a set time, and it is configurable by the admin to say what they want and when they want.  Now using this very basic setup, you can make a configurable plugin for Rocket that you want to make.

Please note that while I tried to include programming best practices, it may not be the best in all areas.  I am including references to files that may not need to be there for example, but I am assuming you would already know to only include what you use. There may also be inconsistencies between parts of the tutorial and in the code style itself.

~Zamirathe

[Back to Part 1](https://github.com/RocketFoundation/Rocket/wiki/Creating-a-Rocket-Plugin)  [Back to Part 2](https://github.com/RocketFoundation/Rocket/wiki/Creating-a-Rocket-Plugin-Part-2)  [Forward to Part 4](https://github.com/RocketFoundation/Rocket/wiki/Creating-a-Rocket-Plugin-Part-4)