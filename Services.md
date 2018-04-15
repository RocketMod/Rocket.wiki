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
            this.chatManager = container.Get<IChatManager>(mappingName or empty);
        }

        protected override void OnLoad()
        {
            chatManager.Broadcast("Hello world!");
        }

        protected override void OnUnload() { }
    }
```

If you have dependencies which load *after* your plugin, you should use the IoC container (2). Otherwise you should use dependency injection (1).

You can get any service (e.g. [[ILogger | Logging]], [[IPermissionManager | Permissions]], [[ITaskScheduler | Scheduling]], [[IEventManager | Eventing]] etc) like this.


Note: IConfiguration and ITranslations are automatically setup for plugins. See [[Configurations]] and [[Translations]].

# Registering own services
To create a service, first make an interface for it:
```cs
public interface IMyService 
{
    bool MyMethod(string parameter);
}
```
If your service is a handler, make it inherit from `IHandler`.

After that add an implementation (the implementation can get other dependencies via Depenedency Injection):
```cs
public class MyService : IMyService
{
    private readonly IChatManager chatManager;
    public MyService(IChatManager chatManager) 
    {
       this.chatManager = chatManager; 
    }
    public bool MyMethod(string parameter) 
    {
        // Do something
    }
}
```

Now go to the "Properties" section of your Project, and add a new class. Name it DependencyRegistrator and make it inherit from IDependencyRegistrator:

```cs
namespace MyPluginNamespace.Properties
{
    public class DependencyRegistrator : IDependencyRegistrator
    {
        public void Register(IDependencyContainer container, IDependencyResolver resolver)
        {
        }
    }
}
```

After that, register your service like this:
```cs
public void Register(IDependencyContainer container, IDependencyResolver resolver)
{
     container.RegisterSingletonType<IMyService, MyService>(myMappingName or empty); // use this if its a singleton dependency
     container.RegisterType<IMyService, MyService>(myMappingName or empty); // use this if its a transient dependency 
     //You can also use RegisterInstance and RegisterSingletonInstance if you want to register an instance
}
```

Other plugins can now add IMyService to their constructor or use container.Get<IMyService>(<mapping name>)!

You can also implement a [[built in service | List of all Services in RocketMod 5 and implementations]] and replace it this way.

For information about mapping names, see below.

# Difference between Transient and Singleton dependencies
Singleton dependencies share the same instance across all injections. Transient dependencies are always created new on each injection.

For example, IConfiguration and ITranslations are transient, because plugins don't share the same config. Each IConfiguration and ITranslation is created new on each `container.Get<>` or injection to constructor. Meanwhile, stuff like IEventManager and IPermissionManagers are shared, because these are always the same for all plugins.

# Mapping names
When getting or setting dependencies, you can use mapping names. For example, to get JsonConfiguration and not the default configuration, you can use `container.Get<IConfiguration>("json")`. When the mapping name is `null`, it will be the default provider for that interface when no mapping name is given (and the one used for dependency injection).

Make sure that your own services always have at least 2 mapping names: one unique to identify your provider and one which is set to `null` so it will act as default service implementation.

**NOTE**: If you are registering one of the following providers, DO NOT INCLUDE "null" MAPPING (your providers name as mapping name).
* IPermissionsProvider
* ICommandHandler
* ICommandProvider

These services are automatically proxied. See [[Service Proxy]] for more information.