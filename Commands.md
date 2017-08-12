> **Important: Now, you can find all commands available on your server on the file "Commands.config.xml", you can in this file enable/disable commands and adjust the priority. It contains also commands of plugins.**

> **Important: The examples in here may be outdated, feel free to help us keeping them up to date, you can simply edit them if you are logged in on GitHub.**

***

This is a list of all of the commands available in Rocket.  This does not include any commands added by plugins.

### Admin
* **/admin** **&lt;player>** - adds the specified player to admin list
* **/broadcast** **&lt;message>** - broadcasts a message to server
* **/exec** **&lt;command>** - executes command from console
* **/exit** - disconnects you from server
* **/god** - turns on and off god mode
* **/heal [player]** - heals a given player / leave blank for self-heal
* **/help** - shows help information
* **/i** **&lt;item>** **[amount]** - gives you items
* **/item** **&lt;item>** **[amount]** - gives you items
* **/more** **<amount>** - gives more items
* **/tp &lt;player>** - teleports you to a given player
* **/tphere** **&lt;player>** - teleports a given player to you
* **/unadmin** **&lt;player>** - removes the specified player from admin list
* **/vanish** - turns on and off invisibility to other players
* **/v** **&lt;vehicle>** - gives you a vehicle

### Features
* **/compass** - tells you what direction you are facing
* **/effect** **&lt;effect id>** - spawns Unturned effect
* **/home**- teleports you to your last bed placed

### Informative
* **/investigate** **&lt;player>** - tells you the player's Steam 64 id
* **/p &lt;player&gt;** - shows your permissions, or the permissions of others (p)
* **/p reload** - reloads the permissions (p.reload)
* **/p [add | remove] &lt;player&gt; &lt;group&gt;** - add / remove player to group (p.add, p.remove)
* **/rocket &lt;plugins | reload&gt; | &lt;reload | unload | load&gt; &lt;plugin&gt;** - Reloading Rocket or individual plugins (rocket.plugins, rocket.reload, rocket.reloadplugin, rocket.unloadplugin, rocket.loadplugin)

### Hints
* By default a permission required to execute command is its name (/kit would require **kit**). 
* If you grant multi-level permissions (like **kit.test**) the player is automatically granted the kit permission. 
* If you grant wildcard permissions (like **kit.&#42;**) the player is automatically granted the kit, and all permissions starting with, "kit."
* All Unturned commands are prefixed with a **/**. 
* All rocket commands use a space as the parameter separator. Rocket command parameters with spaces in them, like a player name, or an item name, will need to be encased in quotes.
* Player, vehicle or item parameters can be either their name or IDs.
* All commands are available to admins. 