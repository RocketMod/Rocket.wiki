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
  <JoinMessage>{0} connected to the server</JoinMessage>
  <LeaveMessage>{0} disconnected from the server</LeaveMessage>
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
###JoinMessage
Message format for the join messages (Has to include {0} as placeholder for the charactername)
###LeaveMessage
Message format for the leave messages (Has to include {0} as placeholder for the charactername)