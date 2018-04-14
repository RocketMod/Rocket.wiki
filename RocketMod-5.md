Sandbox is the code name of our current rework. Going forward with RocketMod and eventually version 5 we plan to redesign the core to have all its functionalities completely modular. Interface behaviors - we are calling them "Providers" are defined and our own implementations are created first. There will be a loading mechanism to allow customizing and extending every bit of it. 

The theory:

First off, the supported Unity3D game serves as a provider and therefore implementation of the RocketMod Implementation interface. The implementation provider forces the game to offer certain additional providers like the generic command provider or the player provider that wraps around specific implementation. 

The next core feature is a public persistence API that offers a generalized way of storing data. Data Providers are special as they force a certain format of data to be stored in the persistence API without it being tied to a special storage mechanism. They simply *provide* the data for the translations, configurations, permissions and also add functionality around the data.

Plugins will come out of the plugin providers, allowing developers to add their own plugin providers ('loaders') and offer wrapping interpreters for other scripting languages and interaction between them.

Finally, all kinds of game logic will be covered with general providers like command providers, remoting, logging and game object data. These provider may come out of different sources, maybe the implementation, maybe other plugins. 


While we maintain the work with Unturned and the coverage of its game functionalities, we plan on extending RocketMod to the point where all of its generalized features are easily adaptable for other games. 