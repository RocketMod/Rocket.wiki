## Basics
Rocket handles permissions in the file 
```
Unturned\<Instance>\Rocket\Permissions.config.xml
```

This file contains basic options to customize the permission features, groups with permissions and assignments and a whitelist for groups.

This is how a permissionfile could look like:

```xml
<?xml version="1.0" encoding="utf-8"?>
<Permissions xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xmlns:xsd="http://www.w3.org/2001/XMLSchema">
  <ShowGroup>true</ShowGroup>
  <DefaultGroupName>default</DefaultGroupName>
  <AdminGroupDisplayName>Admin</AdminGroupDisplayName>
  <Format>[{0}] </Format>
  <WebPermissionsUrl> </WebPermissionsUrl>
  <WebCacheTimeout>60</WebCacheTimeout>
  <Groups>
    <Group>
      <Id>default</Id>
      <DisplayName>Guest</DisplayName>
      <Commands>
        <Command>p</Command>
        <Command>p.reload</Command>
        <Command>reward</Command>
        <Command>balance</Command>
        <Command>pay</Command>
      </Commands>
    </Group>
    <Group>
      <Id>moderator</Id>
      <DisplayName>Moderator</DisplayName>
      <Members>
        <Member>76561197960287930</Member>
      </Members>
      <Commands>
        <Command>p</Command>
        <Command>tp</Command>
        <Command>tphere</Command>
        <Command>i</Command>
        <Command>test</Command>
      </Commands>
    </Group>
  </Groups>
  <WhitelistedGroups />
  <ReservedSlotsGroups />
  <ReservedSlots>0</ReservedSlots>
  <NotWhitelistedMessage>you are not whitelisted.</NotWhitelistedMessage>
  <AllSlotsReservedMessage>all slots are in use</AllSlotsReservedMessage>
</Permissions>
```

## Detailed explanations

###ShowGroup
Whether to show group in chat or not (Not implemented yet)

###DefaultGroupName
The Id of the group that guests are in

###AdminGroupDisplayName
The display name of /admin made admins

###Format
The format of the plugin prefix in chat (Not implemented yet)

###WebPermissionsUrl
**WebPermissions** is a feature that allows you to host a list of groups on a web server. This enables server administrators to map the groups to groups from a forum software - for example, and makes it easier to distribute one set of groups & permissions across multiple servers.

The hosted permissions file is a stripped down permissions file that basically contains the following:
```xml

<?xml version="1.0" encoding="utf-8"?>
 <Permissions xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xmlns:xsd="http://www.w3.org/2001/XMLSchema">
 <Groups>
    <Group>
      <Id>default</Id>
      <DisplayName>Guest</DisplayName>
      <Commands>
        <Command>reward</Command>
        <Command>balance</Command>
        <Command>pay</Command>
      </Commands>
    </Group>
    <Group>
      <Id>moderator</Id>
      <DisplayName>Moderator</DisplayName>
      <Members>
        <Member>76561197960287930</Member>
      </Members>
      <Commands>
        <Command>tp</Command>
        <Command>tphere</Command>
        <Command>i</Command>
        <Command>test</Command>
      </Commands>
    </Group>
  </Groups>
</Permissions>
```
###WebPermissionsTimeout
This defines the interval in seconds **WebPermissions** will retrieve new groups from your web server.

###Groups
**Id**: The internal name of this group

**Displayname**: The display name of this group shown in the chat (Not implemented yet)

**Commands**: List of commands this group can execute

**Members**: List of CSteamIDs aka. STEAMID64

###WhitelistedGroups 
If you want to limit the access to your server to a specific group in the permissions you can setup this list to contain the **Id**s of those groups.
Example: 
```xml
<WhitelistedGroups>
<WhitelistedGroup>moderator</WhitelistedGroup>
<WhitelistedGroup>vip</WhitelistedGroup>
</WhitelistedGroups>
```
###NotWhitelistedMessage
If **WhitelistedGroups** are setup you can specify the kick message to not-whitelisted players here. 
_Notice: The kickmessage will be: You are kicked from this server because <NotWhitelistedMessage&gt;._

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

###AllSlotsReservedMessage
If **ReservedSlotsGroups** are setup you can specify the kick message to not-reserved players here if the server is full. 
_Notice: The kickmessage will be: You are kicked from this server because <AllSlotsReservedMessage&gt;._