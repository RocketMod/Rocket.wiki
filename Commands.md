> **Important: The examples in here may be outdated, feel free to help us keeping them up to date, you can simply edit them if you are logged in in GitHub.**

***

This is a list of all of the commands available in Rocket.  This does not include any commands added by plugins.

### Admin
* **/god** - turns on and off god mode
* **/i** **&lt;item id / "name">** **[amount]** - gives you items
* **/v** **&lt;vehicle id / "name">** - gives you a vehicle
* **/tp &lt;player id / "name">** - teleports you to a given player
* **/tphere** **&lt;player id / "name">** - teleports a given player to you
* **/heal [player id / "name"]** - heals a given player / leave blank for self-heal
* **/vanish** - turns on and off invisibility to other players
* **/investigate** **&lt;"player name">** - tells you the player's Steam 64 id.
* **/clear** - Marks ALL 'loot' items for deletion (useful for buggy item spawns / leftovers, etc)

### Features
* **/home**- teleports you to your last bed placed
* **/compass** - tells you what direction you are facing

### Informative
* **/p &lt;player&gt; [group]** - Sets a Rocket permission group of a specific player
* **/rocket &lt;plugins | reload&gt; | &lt;reload | unload | load&gt; &lt;plugin&gt;** - Reloading Rocket or individual plugins

  Permissions:
  * rocket.plugins
  * rocket.reload
  * rocket.reloadplugin
  * rocket.unloadplugin
  * rocket.loadplugin

All Unturned commands are prefixed with a **/** instead of **@**. All rocket commands use a space as the parameter separator instead of a forward slash. Rocket command parameters with spaces in them, like a player name, or an item name, will need to be encased in quotes.

All commands are available to admins.  All other groups will only have access to the commands listed in the Permissions.config.xml file.