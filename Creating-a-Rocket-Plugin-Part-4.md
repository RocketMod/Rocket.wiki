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
                 RocketChat.Say("Hello!");
            }

            public void FixedUpdate()
            {
                if (this.Loaded)
                    this.checkChat();
            }
        }
    }