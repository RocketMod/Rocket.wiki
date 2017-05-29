Todo:
- Explain Providers
- Explain Database ORM
- Explain CommandContext
- Explain Sandbox Checker
- Explain Scripts

When migrating to the new RocketMod 5, you should first reference the new assemblies. Do not forget to add a reference to `Rocket.Plugins.Native.dll` (there should be also references to `Rocket.API.dll`, `Rocket.Core.dll` and `Rocket.Unturned.dll`).
 
After that, change the `<MyPlugin> : RocketPlugin<X>` part of your main plugin file to  `<MyPlugin> : NativeRocketPlugin<X>`.

Now update your API usage, below you can see what has changed.

# Common API Changes

| **Old API**                                     | **New API**                             |
|-------------------------------------------------|-----------------------------------------|
| UnturnedChat.Say                                | R.Implementation.Chat.Say               |
| RocketPlugin<>                                  | NativeRocketPlugin<>                    |
| IRocketCommand.Execute(IRocketPlayer, string[]) | IRocketCommand.Execute(ICommandContext) |
| R.Translation                                   | R.Translations                          |
| Logger.Debug / Logger.Info ...                  | R.Logger.Log                            |
| Any event (OnXXXX) (e.g. OnPlayerConnected)     | See new Event API                       |
| IRocketPermissionsProvider                      | IRocketPermissionDataProvider           |

# Permission changes
For better provider integrations `bool IRocketPermissionsProvider.HasPermission(IRocketPlayer, List<string>)` has been changed to `PermissionResult IRocketPermissionDataProvider.HasPermission(IRocketPlayer, string)`. PermissionResult can return "Grant" (explicit allow), "Deny" (explicit disallow) or "Default" (not set; should be handled the same as "Deny" but is up to the plugin using it).

Permission plugins will have to implement a provider extending IRocketPermissionsProvider and register it.

# Events
See [[Event API]]

# Providers
See [[Providers]]