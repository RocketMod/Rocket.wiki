> **Important: The examples in here may be outdated, feel free to help us keeping them up to date, you can simply edit them if you are logged in in GitHub.**

***

This is a list of all of the commands available in Rocket.  This does not include any commands added by plugins.

### Admin
* **/exec** **&lt;"command">** - executes command from console
* **/admin** **&lt;"player name">** - adds the specified player to admin list
* **/unadmin** **&lt;"player name">** - removes the specified player from admin list
* **/god** - turns on and off god mode
* **/vanish** - turns on and off invisibility to other players
* **/heal [player id / "name"]** - heals a given player / leave blank for self-heal
* **/i** **&lt;item id / "name">** **[amount]** - gives you items
* **/item** **&lt;item id / "name">** **[amount]** - gives you items
* **/v** **&lt;vehicle id / "name">** - gives you a vehicle
* **/tp &lt;player id / "name">** - teleports you to a given player
* **/tphere** **&lt;player id / "name">** - teleports a given player to you
* **/broadcast** **&lt;"message">** - broadcasts a message to server
* **/exit** - disconnects you from server
* **/help** - shows help information

### Features
* **/compass** - tells you what direction you are facing
* **/effect** **&lt;effect id>** - spawns Unturned effect
* **/home**- teleports you to your last bed placed

### Informative
* **/p &lt;player&gt; [group]** - shows your permissions or sets a Rocket permission group of a specific player
* **/permissions &lt;player&gt; [group]** - shows your permissions or sets a Rocket permission group of a specific player
* **/rocket &lt;plugins | reload&gt; | &lt;reload | unload | load&gt; &lt;plugin&gt;** - Reloading Rocket or individual plugins
* **/investigate** **&lt;"player name">** - tells you the player's Steam 64 id

  Permissions:
  * rocket.plugins
  * rocket.reload
  * rocket.reloadplugin
  * rocket.unloadplugin
  * rocket.loadplugin

All Unturned commands are prefixed with a **/** instead of **@**. All rocket commands use a space as the parameter separator instead of a forward slash. Rocket command parameters with spaces in them, like a player name, or an item name, will need to be encased in quotes.

All commands are available to admins. All other groups will only have access to the commands listed in the Permissions.config.xml file.