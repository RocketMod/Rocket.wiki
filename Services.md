With RocketMod 5 the [IoC pattern](https://stackoverflow.com/questions/3058/what-is-inversion-of-control) is used.

# Getting Dependencies / Services
For example, if you want to access the IChatManager, you can use any of these 2 ways:

1. Using Dependency Injection (preferred way):
```cs
    public class MyPlugin : Plugin
    {
        private readonly IChatManager chatManager;

        public HelloWorldPluginMain(IDependencyContainer container, IChatManager chatManager) : base("HelloWorldPlugin",
            container)
        {
            this.chatManager = chatManager;
        }

        protected override void OnLoad()
        {
            chatManager.Broadcast("Hello world!");
        }

        protected override void OnUnload() { }
    }
```

2. Using IoC Container:
```cs
    public class MyPlugin : Plugin
    {
        private readonly IChatManager chatManager;

        public HelloWorldPluginMain(IDependencyContainer container) : base("HelloWorldPlugin",
            container)
        {
            this.chatManager = container.Get<IChatManager>();
        }

        protected override void OnLoad()
        {
            chatManager.Broadcast("Hello world!");
        }

        protected override void OnUnload() { }
    }
```

If you have dependencies which load *after* your plugin, you should use the IoC container (2). Otherwise you should use dependency injection (1).

You can get any service (e.g. ILogger, IPermissionManager, ITaskScheduler etc) like this.


Note: IConfiguration and ITranslations are automatically setup for plugins. See [[Configurations]] and [[Translations]].

# Registering own services
