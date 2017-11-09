> **Important: The examples in here may be outdated, feel free to help us keeping them up to date, you can simply edit them if you are logged in on GitHub.**

***

## Basics
You can specify settings to Rocket on a per server instance level in 
```
Unturned\<Instance>\Rocket\Rocket.config.xml
```
This is how a Rocket settings file will look like by default:
```xml
<?xml version="1.0" encoding="utf-8"?>
<RocketSettings xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xmlns:xsd="http://www.w3.org/2001/XMLSchema">
  <RCON Enabled="false" Port="27115" Password="changeme" />
  <AutomaticShutdown Enabled="false" Interval="86400" />
  <WebConfigurations Enabled="false" Url="" />
  <WebPermissions Enabled="false" Url="" Interval="180" />
  <LanguageCode>en</LanguageCode>
  <MaxFrames>60</MaxFrames>
</RocketSettings>
```
## Detailed explanations

### RCON
The Rcon implementation is a simple telnet server that can be used with the build in client in Windows or Putty.;
This is the password you have to login with.

### AutomaticShutdown
Interval in seconds the server is automaticly shutdown (in order to restart with an external restart script for example).

### WebConfigurations
URI to the WebConfigurations XML, if set Rocket will initially retreive it from there. (There is an example (here)[https://gist.github.com/fr34kyn01535/802cf6c5ce62428c47fe].)

### WebPermissions
WebPermissions is a feature that allows you to host a list of groups on a web server. This enables server administrators to map the groups to groups from a forum software - for example, and makes it easier to distribute one set of groups & permissions across multiple servers. The hosted permissions contains the following the same as the generated config file. Remember this, as the format of the permission file can change, and the web permissions output then has to be changed accordingly.

URI to the WebPermissions XML, if set Rocket will retrieve it from there.;
The interval that Rocket will wait before it will update the WebPermissions XML.

### LanguageCode
Translations to use for all plugins and Rocket.

### MaxFrames
Limit maximal client frames per second.