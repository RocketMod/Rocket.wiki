## Basics
You can specify settings to Rocket on a per server instance level in 
```
Unturned\<Instance>\Rocket\Rocket.config.xml
```
This is how a Rocket settings file could look like:
```xml
<?xml version="1.0" encoding="utf-8"?>
<RocketSettings xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xmlns:xsd="http://www.w3.org/2001/XMLSchema">
  <MinimalRCON>false</MinimalRCON>
  <RCONPassword>superbadasspassword</RconPassword>
  <RCONPort>27020</RconPort>
  <EnableJoinLeaveMessages>false</EnableJoinLeaveMessages>
  <AutomaticShutdownInterval>600</AutomaticShutdownInterval>
  <AutomaticShutdownClearLevel>true</AutomaticShutdownClearLevel>
  <AutomaticShutdownClearPlayers>true</AutomaticShutdownClearPlayers>
  <LanguageCode>en</LanguageCode>
  <WebPermissions />
  <WebPermissionsUpdateInterval>60</WebPermissionsUpdateInterval>
  <WebConfigurations />
</RocketSettings>
```
## Detailed explanations
###TextCommands
Add commands that trigger chat messages when executed
###RCONPort
Set the Port to a number above 1 to have RCON be enabled
###MinimalRCON
Whether the minimal **[RCON]** server or the telnet server should should be used.
The Rcon implementation is a simple telnet server that can be used with the build in client in Windows or Putty.
###RCONPassword
This is the password you have to login with
###EnableJoinLeaveMessages
Enable the messages on join / leave
###AutomaticShutdownInterval
Interval in seconds the server is automaticly shutdown (in order to restart with an external restart script for example)
###AutomaticShutdownClearLevel
If set to true, Rocket will flush the level data when automatic shutdown fires
###AutomaticShutdownClearPlayers
If set to true, Rocket will flush the players data when automatic shutdown fires
###LanguageCode
Translations to use for all plugins and Rocket
###WebPermissions
URI to the WebPermissions XML, if set Rocket will retreive it from there
###WebPermissionsUpdateInterval
Interval that Rocket will wait before it will update the WebPermissions XML
###WebConfigurations
URI to the WebConfigurations XML, if set Rocket will retreive it from there