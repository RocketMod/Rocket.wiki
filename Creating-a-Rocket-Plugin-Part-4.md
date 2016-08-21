> **Important: The examples in here may be outdated, feel free to help us keeping them up to date, you can simply edit them if you are logged in in GitHub. To see working examples of commands, configurations, and MySQL connections check the source code of my plugins on https://github.com/BAMdevelopment**

***

Adding logging in to your console. First, we will revisit the code
        
    protected override void Load()
    {

    }
 
Then we will add

    using Rocket.Core.Logging;

and then we change the code to

    protected override void Load()
    {
        Logger.LogWarning("\tPlugin Loaded Successfully");
    }

This will show the text "Plugin Loaded Successfully" when the plugin loads. 

sample.cs

    using System;
    using Rocket.API;
    using Rocket.Unturned.Plugins;
    using Rocket.Unturned;
    using Rocket.Core.Logging;
    using Rocket.Unturned.Chat; 

    namespace Sample
    {
        public class Sample : RocketPlugin
        {
            private DateTime lastCalled = DateTime.Now;

            protected override void Load()
            {
                Logger.LogWarning("\tPlugin Loaded Sucessfully");
            }
            private void checkChat()
            {
                 if ((DateTime.Now - this.lastCalled).TotalSeconds > 60)
                {
                    SendChat();
                    this.lastCalled = DateTime.Now;
                }
            }

            public static void SendChat()
            {
                 UnturnedChat.Say("Hello!");
            }

            public void FixedUpdate()
            {
                if (this.Loaded)
                    this.checkChat();
            }
        }
    }

Since the changes of 4.6.0.0; RocketChat became UnturnedChat
- Sadusko

[Back to Part 1](https://github.com/RocketFoundation/Rocket/wiki/Creating-a-Rocket-Plugin)  [Back to Part 2](https://github.com/RocketFoundation/Rocket/wiki/Creating-a-Rocket-Plugin-Part-2)  [Back to Part 3](https://github.com/RocketFoundation/Rocket/wiki/Creating-a-Rocket-Plugin-Part-3)