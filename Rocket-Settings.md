## Basics
You can specify settings to Rocket on a per server instance level in 
```
Unturned\<Instance>\Rocket\Rocket.config.xml
```
This is how a Rocket settings file could look like:
```xml
<?xml version="1.0" encoding="utf-8"?>
<RocketSettings xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xmlns:xsd="http://www.w3.org/2001/XMLSchema">
  <TextCommands>
    <TextCommand>
      <Name>rules</Name>
      <Help>Shows the server rules</Help>
      <Text>
        <Line>#1 No offensive content in the chat, respect other players</Line>
        <Line>#2 No bug using, exploiting or abuse of powers</Line>
        <Line>#3 Don't ask admins for items, teleports, loot respawn, ect.</Line>
        <Line>#4 Please speak english in the public chat</Line>
      </Text>
    </TextCommand>
  </TextCommands>
  <EnableRcon>true</EnableRcon>
  <RconPassword>superbadasspassword</RconPassword>
  <RconPort>27020</RconPort>
  <EnableJoinLeaveMessages>false</EnableJoinLeaveMessages>
  <AutomaticShutdownInterval>600</AutomaticShutdownInterval>
  <AutomaticShutdownClearLevel>true</AutomaticShutdownClearLevel>
  <AutomaticShutdownClearPlayers>true</AutomaticShutdownClearPlayers>
</RocketSettings>
```
## Detailed explanations
###TextCommands
Add commands that trigger chat messages when executed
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