The default C# events used with old RocketMod 4 were very limited. It was not possible to have prioritized events. The new API allows controlling lifespan and execution order of events.

## Listening for events
To listen to events, you will have to create a class which implements `IListener`. 
Add methods for your events, e.g. `OnPlayerConnected` (the name of the method is ignored).
The method may only have one parameter, which is the event class it wants to listen to.
Add `[EventHandler]` attribute to your method so it can be registered as listener method.

Do not forget to call `EventManager.AddEventListener(YourPlugin, YourIListener)` on plugin load to register your events. 

### Example listener class

```cs
public class MyEventListener : IEventListener<PlayerConnectedEvent>, IEventListener<PlayerChatEvent>
{
    private IChatManager manager;
    public MyEventListener(IChatManager manager)
    {
        this.manager = manager;
    }

    [EventHandler]
    public void HandleEvent(IEventEmitter emitter, PlayerConnectedEvent @event)
    {
        manager.BroadCast(@event.Player.Name + " joined");
    }

    [EventHandler]
    public void HandleEvent(IEventEmitter emitter, PlayerChatEvent @event)
    { 
        if(ContainsBadWord(@event.Message))
        {
            @event.IsCancelled = true;
        }
    }
}
```

## Event priorities and cancellation
EventHandlers can have priorities by using `[EventHandler(Priority = EventPriority.X)]`
The method with `Lowest` will be executed first, and `Monitor` will be executed last. `Monitor` should be only be used by listener which do not do any changes.
If any event listener decides to cancel the event before your event listener is called, your listener will not be called.
You can use `[EventHandler(IgnoreCancelled = true)]` to receive cancelled events. This also allows you to un-cancel events by setting `Event.IsCancelled` to false.

## Creating custom events (e.g. for other plugins)
Create a new class which extends `Rocket.API.Eventing.Event`. If you want to have it cancellable, add `ICancellableEvent` to it. 

```cs
public class MyEvent: Event, ICancellableEvent
{
        public string SomeData { get; set; }

        public MyEvent() : this(true)
        {

        }

        public MyEvent(bool global = true) : base(global)
        {
        }

        public MyEvent(EventExecutionTargetContext executionTarget = EventExecutionTargetContext.Sync, bool global = true) : base(executionTarget, global)
        {
        }

        public MyEvent(string name = null, EventExecutionTargetContext executionTarget = EventExecutionTargetContext.Sync, bool global = true) : base(name, executionTarget, global)
        {
        }

        public bool IsCancelled { get; set; }
}
```

You can trigger your event like this:

```cs
MyEvent @event = new MyEvent();
@event.SomeData = data; 
eventManager.Emit(plugin, @event, 
    (sender, e) => {
       //event finished and all callbacks were called
       if(@event.IsCancelled) //if your event extends ICancellableEvent
          return;
       // do something with @event.SomeData        
    }); // plugins listening to events can change "SomeData"
```