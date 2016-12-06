# Structure and Conventions of Module Development

Before we start building our module, we should first understand the basic structure of modules. Modules should have a collection of folders, each storing a vital component of the module. 

The following are some examples of vital components which modules should have:
* `/assets` - This folder would contain all the resources related to the module. To organize the resources, folders can be added within this folder.
   * `/blocks` - The definition of blocks go under this folder. The definitions consist of a JSON file which hold special instructions regarding the block. A block may reference one or more textures for it to use.
   * `/prefabs` - JSON files which describes the entity recipes that can be used by the game engine to create the objects in -game. 
   * `/sounds` - Audio files (such as sound effects) to be used in-game.

* `/src` - The source code for custom functionarliy. Generally, this will be custom [Components](https://github.com/MovingBlocks/Terasology/wiki/Entity-System-Architecture) and [Systems](https://github.com/MovingBlocks/Terasology/wiki/Entity-System-Architecture) that make up the core content.

*Please note that this list is not exhaustive, and is an example of a possible module structure.

Another important detail to understand is the namespace for a module. By convention, the namespace is `org.terasology.[NAMEOFTHEMODULE]`, where `[NAMEOFTHEMODULE]` is the name of your module. It is highly recommended to follow this namespace convention to allow your modules to be built and loaded as intended. 
