RocketMod is very easy to implement to your own game:
First import Rocket.API, Rocket.Core, Rocket.Runtime and (if you use .NET 3.5) Rocket.Compability from NuGet.
If you use UnityEngine or UnrealEngine, make sure you also import Rocket.UnityEngine or Rocket.UnrealEngine.

The following services are expected to be implemented (see [[Services]] for registering services using IDependencyRegistrator):
* ITaskScheduler //This is not needed if you use UnityEngine or UnrealEngine packages
* IChatManager
* IPlayerManager

The following events **must** be implemented:
* ImplementationReadyEvent


You can visist [Rocket.Unturned](https://github.com/RocketMod/Rocket.Unturned) for an example implementation.
