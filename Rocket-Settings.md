## Basics
You can specify settings to Rocket on a per server instance level in 
```
Unturned\<Instance>\Rocket\Rocket.config
```
This is how a Rocket settings file could look like:
```xml
<?xml version="1.0" encoding="utf-8"?>
<RocketSettings xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xmlns:xsd="http://www.w3.org/2001/XMLSchema">
  <EnableRcon>true</EnableRcon>
  <RconPassword>superbadasspassword</RconPassword>
  <RconPort>27020</RconPort>
  <EnableJoinLeaveMessages>false</EnableJoinLeaveMessages>
  <AutomaticShutdownNotificationMessage>This server will be restarted in 30 seconds</AutomaticShutdownNotificationMessage>
  <AutomaticShutdownInterval>600</AutomaticShutdownInterval>
  <AutomaticShutdownClearLevel>true</AutomaticShutdownClearLevel>
  <AutomaticShutdownClearPlayers>true</AutomaticShutdownClearPlayers>
</RocketSettings>
```
## Detailed explanations
###EnableRcon
Whether the **RocketRcon** feature should be enabled for this instance or not.
The Rcon implementation is a simple telnet server that can be used with the build in client in Windows or Putty.
###RconPassword
This is the password you have to login with
###RconPort
By default the RconPort setting is set to 0, which means 100 ports above the gameport. If you specify the numeric port this will be overridden.
###EnableJoinLeaveMessages
Enable the messages on join / leave
###AutomaticShutdownInterval
Interval in seconds the server is automaticly shutdown (in order to restart with an external restart script for example)
###AutomaticShutdownClearLevel
If set to true, Rocket will flush the level data when automatic shutdown fires
###AutomaticShutdownClearPlayers
If set to true, Rocket will flush the players data when automatic shutdown fires