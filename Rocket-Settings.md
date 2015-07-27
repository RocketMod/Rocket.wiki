> **Important: The examples in here may be outdated, feel free to help us keeping them up to date, you can simply edit them if you are logged in in GitHub.**

***

## Basics
You can specify settings to Rocket on a per server instance level in 
```
Unturned\<Instance>\Rocket\Rocket.config.xml
```
This is how a Rocket settings file could look like:
```xml
<?xml version="1.0" encoding="utf-8"?>
<RocketSettings xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xmlns:xsd="http://www.w3.org/2001/XMLSchema">
  <LanguageCode>en</LanguageCode>
  <EnableSettingsWatcher>true</EnableSettingsWatcher>
  <EnableJoinLeaveMessages>false</EnableJoinLeaveMessages>
  <AutomaticSaveInterval>300</AutomaticSaveInterval>
  <AutomaticShutdown Enabled="false" Interval="0" />
  <WebPermissions Enabled="false" Url="" Interval="180" />
  <WebConfigurations Enabled="false" Url="" />
  <RCON Enabled="false" Minimal="false" Password="changeme" Port="0" />
  <Game xsi:type="ImplementationSettings">
    <WhitelistedGroups />
    <ReservedSlotsGroups />
    <ReservedSlots>0</ReservedSlots>
    <AutomaticShutdownClearLevel>false</AutomaticShutdownClearLevel>
    <AutomaticShutdownClearPlayers>false</AutomaticShutdownClearPlayers>
  </Game>
</RocketSettings>
```
## Detailed explanations
###LanguageCode
Translations to use for all plugins and Rocket
###EnableSettingsWatcher
Automatically reload settings when they are changed
###EnableJoinLeaveMessages
Enable Messages on join / leave
###AutomaticSaveInterval
Interval in seconds the server is automaticly saves level & playerdata
###AutomaticShutdown
Interval in seconds the server is automaticly shutdown (in order to restart with an external restart script for example)
###WebPermissions
URI to the WebPermissions XML, if set Rocket will retreive it from there, Interval that Rocket will wait before it will update the WebPermissions XML
###WebConfigurations
URI to the WebConfigurations XML, if set Rocket will initially retreive it from there
###RCON
Set the Port to a number above 1 to have RCON be enabled, Whether the minimal **[RCON]** server or the telnet server should should be used.
The Rcon implementation is a simple telnet server that can be used with the build in client in Windows or Putty., This is the password you have to login with
###AutomaticShutdownClearLevel
If set to true, Rocket will flush the level data when automatic shutdown fires
###AutomaticShutdownClearPlayers
If set to true, Rocket will flush the players data when automatic shutdown fires