> **Important: The examples in here may be outdated, feel free to help us keeping them up to date, you can simply edit them if you are logged in in GitHub.**

***
## Basics
Rocket handles permissions in the file 
```
Unturned\<Instance>\Rocket\Permissions.config.xml
```

This file contains basic options to customize the permission features, groups with permissions and assignments and a whitelist for groups.

This is how a permissionfile could look like:

```xml
<?xml version="1.0" encoding="utf-8"?>
<RocketPermissions xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xmlns:xsd="http://www.w3.org/2001/XMLSchema">/2001/XMLSchema">
  <DefaultGroupId>default</DefaultGroupId>
  <Groups>
    <Group>
      <Id>default</Id>
      <DisplayName>Guest</DisplayName>
      <Commands>
        <Command>p</Command>
        <Command>reward</Command>
        <Command>balance</Command>
        <Command>pay</Command>
      </Commands>
    </Group>
    <Group>
      <Id>VIP</Id>
      <DisplayName>VIP</DisplayName>
      <Members>
        <Member>76561198016438091</Member>
      </Members>
      <Commands>
        <Command>p</Command>
        <Command>reward</Command>
        <Command>balance</Command>
        <Command>pay</Command>
      </Commands>
      <ParentGroups />
    </Group>
  </Groups>
</RocketPermissions>
```

## Detailed explanations

###DefaultGroupId
The Id of the group that guests are in

###WebPermissionsUrl
**WebPermissions** is a feature that allows you to host a list of groups on a web server. This enables server administrators to map the groups to groups from a forum software - for example, and makes it easier to distribute one set of groups & permissions across multiple servers.
The hosted permissions contains the following the same as the generated config file. Remember this, as the format of the permission file can change, and the web permissions output then has to be changed accordingly.

P.S. There is an alternative to WebPermissions: https://dev.rocket.foundation/plugins/light/

###WebPermissionsTimeout
This defines the interval in seconds **WebPermissions** will retrieve new permissions from your web server.

###Groups
**Id**: The internal name of this group

Example:
```
<Id>default</Id>
```
or:
```
<Id>admin</Id>
```

**Displayname**: The display name of this group shown in the chat (Not implemented yet)

Example:
```
<DisplayName>Guest</DisplayName>
```
or:
```
<DisplayName>Admin</DisplayName>
```

**Commands**: List of commands this group can execute

Example:
```
<Commands>help</Commands>
<Commands>kit.starter</Commands> // If using Kit
<Commands>givekit.starter</Commands> // If using GiveKit
```
P.S kit.starter is for the Kit plugin (https://dev.rocket.foundation/plugins/kits/)
P.S.S givekit.starter is for the Apok Give Kit plugin (https://dev.rocket.foundation/plugins/apok-give-kit/)

**Members**: List of CSteamIDs aka. STEAMID64

Example:
```
<Members>76561198045302269</Members>
<Members>76561198045302269</Members>
````

**ParentGroups**: List of groups from which the permissions will be taken

Example:
```
<ParentGroups>deault</ParentGroups>
```
###WhitelistedGroups 
If you want to limit the access to your server to a specific group in the permissions you can setup this list to contain the **Id**s of those groups. 
**Important: The vanilla whitelist has to be disabled for this to work!**

Example: 
```xml
<WhitelistedGroups>
<WhitelistedGroup>moderator</WhitelistedGroup>
<WhitelistedGroup>vip</WhitelistedGroup>
</WhitelistedGroups>
```

###ReservedSlotsGroups
If you want to reserve slots to players in a specific group you can setup this list to contain the **Id**s of those groups.
Example: 
```xml
<ReservedSlotsGroups>
<ReservedSlotsGroup>moderator</ReservedSlotsGroup>
<ReservedSlotsGroup>vip</ReservedSlotsGroup>
</ReservedSlotsGroups>
```

###ReservedSlots
The amount of slots to reserve to players from the groups specified in **ReservedSlotsGroups**