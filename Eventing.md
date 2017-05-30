The default C# events used with old Rocket API were very limited. It was not possible to have prioritized events. The new API allows controlling lifespan and execution order of events.

## Listening for events
To listen to events, you will have to create a class which implements `IListener`. 
Add methods for your events, e.g. `OnPlayerConnected` (the name of the method is ignored).
The method may only have one parameter, which is the event class it wants to listen to.
Add `[EventHandler]` attribute to your method so it can be registered as listener method.

Do not forget to call `EventManager.RegisterEvents(IListener, IRocketPlugin)` on plugin load to register your events. 


### Example listener class

```
public class MyEventListener : IListener
{
    public void Register(IRocketPlugin plugin)
    {
        EventManager.RegisterEvents(this, plugin);
    }

    [EventHandler]
    public void OnPlayerConnected(PlayerConnectedEvent @event)
    {
        R.Implementation.Chat.Say("Hello, " + @event.Player.DisplayName + "!");
    }

    [EventHandler]
    public void OnPlayerChat(PlayerChatEvent @event)
    { 
        if(ContainsBadWord(@event.Message))
        {
            @event.IsCancelled = true;
        }
    }
}
```

```
MyEventListener listener = new MyEventListener();
listener.Register(this);
```

## Event priorities and cancellation
EventHandlers can have priorities by using `[EventHandler(Priority = EventPriority.X)]`
The method with `LOWEST` will be executed first, and `MONITOR` will be executed last. `MONITOR` should be only be used by listener which do not do any changes.
If any event listener decides to cancel the event before your event listener is called, your listener will not be called.
You can use `[EventHandler(IgnoreCancelled = true)]` to receive cancelled events. This also allows you to un-cancel events by setting `Event.IsCancelled` to false.

## Creating custom events (e.g. for other plugins)
Create a new class which extends `Rocket.API.Event.Event`. If you want to have it cancellable, add `ICancellableEvent` to it. You can trigger your event like this:

```
MyEvent @event = new MyEvent();
@event.Data = data; 
@event.Fire(); // plugins listening to events can change "Data"

if(@event.IsCancelled) //if your event extends ICancellableEvent
   return;
// do something with @event.Data 
```