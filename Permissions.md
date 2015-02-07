Configure Permissions

Basic Configuration

 

Options:

ShowGroup: Whether to show group in chat or not (Not implemented yet)

DefaultGroupName: The name of the group that guests are in

AdminGroupDisplayName: The display name of /admin made admins

Format: The format of the plugin prefix in chat (Not implemented yet)

 

Groups:

Name: The internal name of this group

Displayname: The display name of this group shown in the chat (Not implemented yet)

Commands: List of commands this group can execute

Members: List of CSteamIDs aka. STEAMID64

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
      <Name>default</Name>
      <DisplayName>Guest</DisplayName>
      <Commands>
        <Command>reward</Command>
        <Command>balance</Command>
        <Command>pay</Command>
      </Commands>
    </Group>
    <Group>
      <Name>moderator</Name>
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
  <WhitelistedGroups />
  <NotWhitelistedMessage>you are not whitelisted.</NotWhitelistedMessage>
</Permissions>```


If you want to enable the whitelist you have to change the line#
`<WhitelistedGroups />`

to

`<WhitelistedGroups>
<WhitelistedGroup>moderator</WhitelistedGroup>
<WhitelistedGroup>vip</WhitelistedGroup>
</WhitelistedGroups>`

Change the contents of this element to a list of whatever groups you want whitelisted.

 

Extended configuration - Setup WebPermissions

Rocket can retrieve permissions from a XML file over the internet. This is helpful when trying to sync groups and permissions across multiple servers.

Rocket Permissions file:

WebPermissionsUrl: The URL of the permissions file on the interwebz (Could be generated from a CMS)

WebCacheTimeout: Time in seconds before Rocket tries to retrieve a newer permissions file

