Todo:
- Explain Providers
- Explain Database ORM
- Explain where stuff migrated (eg chat)
- Explain CommandContext
- Explain new Event system
- Explain Sandbox Checker
- Explain Scripts

# Common API Changes

| **Old API**                                     | **New API**                             |
|-------------------------------------------------|-----------------------------------------|
| UnturnedChat.Say                                | R.Implementation.Chat.Say               |
| IRocketPlugin                                   | NativeRocketPlugin                      |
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
## Getting provider implementations
## Registering custom providers 
## Registering custom provider implementations
## Provider proxies