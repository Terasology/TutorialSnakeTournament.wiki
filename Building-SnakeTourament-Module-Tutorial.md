## Structure and Conventions of Module Development

Before we start building our module, we should first understand the basic structure of modules. Modules should have a collection of folders, each storing a vital component of the module. 

The following are some examples of vital components which modules should have:
* `/assets` - This folder would contain all the resources related to the module. To organize the resources, folders can be added within this folder.
   * `/blocks` - The definition of blocks go under this folder. The definitions consist of a JSON file which hold special instructions regarding the block. A block may reference one or more textures for it to use.
   * `/prefabs` - JSON files which describes the entity recipes that can be used by the game engine to create the objects in -game. 
   * `/sounds` - Audio files (such as sound effects) to be used in-game.

* `/src` - The source code for custom functionarliy. Generally, this will be custom [Components](https://github.com/MovingBlocks/Terasology/wiki/Entity-System-Architecture) and [Systems](https://github.com/MovingBlocks/Terasology/wiki/Entity-System-Architecture) that make up the core content.

*Please note that this list is not exhaustive, and is an example of a possible module structure.

Another important detail to understand is the namespace for a module. By convention, the namespace is `org.terasology.[NAMEOFTHEMODULE]`, where `[NAMEOFTHEMODULE]` is the name of your module. It is highly recommended to follow this namespace convention to allow your modules to be built and loaded as intended. 

## Setting up your Workspace

Before starting, you may want to familiarize yourself with the getting started wiki pages on the Terasology github site.  
* [Developing Modules](https://github.com/MovingBlocks/Terasology/wiki/Developing-Modules)

Please get the Terasology source and plunk it on your hard drive somewhere. For more information on how to do so, please refer to the [Preparing an Engine Workspace] (https://github.com/MovingBlocks/Terasology/wiki/Preparing-an-Engine-Workspace) guide

To create your new module via the command line of your Terasology project folder, run `gradlew createModuleSnakeTournament` (UNIX OS) or `./gradlew createModuleSnakeTournament` (Windows OS). This will create the folder structure you need to get started creating a module. The folder named 'SnakeTournament' and will be located in `Terasology/modules`, and will also contain have the basic structure of a module already created for you.

Inside your 'SnakeTournament' file, you will find `module.txt`. Adjust `module.txt` so that it reflects the module you will be making.

To activate Git for your new module, navigate to the 'SnakeTournament' folder (`cd modules/SnakeTournament`) and run `git init`.

To connect your module to GitHub, you have two options

1. Ask a project staff member to create a module repository under the [Terasology organization on GitHub](https://github.com/Terasology) and grant you access

2. Create your own module repository on your personal GitHub account.

Upon having you GitHub module repository set up, while in `modules/SnakeTournament`, run `git remote add origin https://github.com/[USERNAME]/SnakeTournament`, with [USERNAME] replaced by 'Terasology' (if you went with the first option) or your personal GitHub account name (if you went with the second option).

Then, we need to create the project file for IntelliJ using:
`gradlew idea` (UNIX OS) or `./gradlew idea` (Windows OS). To open the file in IntelliJ, run IntelliJ, selected 'Open,' then open the 'Terasology.ipr' file, which will be located in your Terasology folder (where you saved your Terasology source).

## Coding the Module

**If you do not understand what we're building, please refer to [Snake](https://en.wikipedia.org/wiki/Snake_(video_game)). In short, we are building a module which will allow players to simulate the game Snake in Terasology.**

### Creating the 'Snake's tail
To simulate the 'Snake's tail,' we are going to create the system that spawns blocks in the world behind the player's character.  We do this by creating a component system that listens to all the movement events from all the characters and places a block in the world once they leave a block.

First, start off by creating class `org.terasology.snakeTournament.systems.BlockTrailAuthoritySystem`.  To create a class, right-click where you want the class to be created, select 'New,' and then select 'Java Class.' We will extend the provided convenience class BaseComponentSystem which gives us the underlying plumbing for free. 

We also need to decorate this class with the `@RegisterSystem` so that the game engine knows to load this with the other game mechanisms.
```java
@RegisterSystem
public class BlockTrailAuthoritySystem extends BaseComponentSystem { }
```

Now we are ready to hook in to the moved event for characters in the game so that we can spawn blocks behind them. Method signatures for events follow a pattern similar to below.  Note that the EntityRef is the game entity that the event was triggered on. `@ReceiveEvent` lets the engine know that this is an event handler for the event listed as the first parameter.

```java
@ReceiveEvent
public void onCharacterMoved(MovedEvent event, EntityRef character) { }
```

From here it is a matter of creating your logic that you want to happen whenever a character moves.  In our case, we are going to...

1. Find the character's previous position
2. Check if it is different from the current position
3. If not the same, insert blocks into the world

Your class will now look something like this:
```java
@RegisterSystem(RegisterMode.AUTHORITY)
public class BlockTrailAuthoritySystem extends BaseComponentSystem {
    @In
    WorldProvider worldProvider;
    @In
    BlockManager blockManager;
    
    /**
     *The method which creates a block behind the character upon movement
     *@param event        The event which the method is to be triggered by
     *@param character    The player which we're going to place blocks behind
    */    
    @ReceiveEvent
    public void onCharacterMoved(MovedEvent event, EntityRef character) {
        // calculate our previous position by subtracting the delta
        Vector3f previousPosition = new Vector3f(event.getPosition());
        previousPosition.sub(event.getDelta());

        // find out the current and previous block positions
        // offset by 0.5 to account for the fact that blocks are center aligned on the whole numbers
        Vector3i previousBlockPosition = new Vector3i(previousPosition, 0.5f);
        Vector3i currentBlockPosition = new Vector3i(event.getPosition(), 0.5f);

        // check if we are in a different block position
        if (!previousBlockPosition.equals(currentBlockPosition)) {
            // get the block that we are going to insert into the world
            Block trailBlock = blockManager.getBlock("Core:Stone");

            // put a block into the world at our previous block position
            worldProvider.setBlock(previousBlockPosition, trailBlock);
            // characters are approximately 2 blocks tall, add another block at the head level
            previousBlockPosition.add(0, 1, 0);
            worldProvider.setBlock(previousBlockPosition, trailBlock);
        }
    }
}
```

There are a few parts that I have not mentioned yet:
- The `@In` annotation allows for dependency injection from the Terasology game engine.  These fields are set after your component system is instantiated from the already created cache of systems.
- `blockManager.getBlock("Core:Stone")` this uses the uri convention of "ModuleName:BlockName"
- `@RegisterSystem(RegisterMode.AUTHORITY)` You may have been wondering why we called our class an "Authority" system.  That is because we want it to only run on the server side.  The changes we do from the server side will be propagated to all the other connected player's client.

### Ending Game when Player is Stuck

Today we are going to do more with events.  We are going to send and consume our own event.

But first, let us create a scenario.  We want to be able to determine when a player gets trapped between blocks and can no longer move (thus creating our snake game lose condition).  To do this, we need to add some logic that can check each of the horizontal sides of the player, and determine if they are all not air:

```java
/**
 *Checks to see if the player is trapped 
 *@param position   The position of the player
 *@return           True if the player is trapped
*/
private boolean isPositionTrapped(Vector3i position) {
    // check to see if all adjacent blocks are not air
    int surroundedSideCount = 0;
    //For every side surrounding the player
    for (Side side : Side.horizontalSides()) {
        Vector3i adjacentBlockPosition = side.getAdjacentPos(position);
        //If block is not air, then increase surroundedSideCount by 1
        if (worldProvider.getBlock(adjacentBlockPosition) != BlockManager.getAir()) {
            surroundedSideCount++;
        }
    }
    //Return True if all four sides are occupied by blocks other than air blocks
    return surroundedSideCount == 4;
}
```

We then need to plug this method in just after we put a trailing block into the world. But before we do this, let us create an event specific to being trapped that we can trigger when the player is trapped. Create a new class that implements `Event` and give it an appropriate name like this:
```java
public class CharacterTrappedEvent implements Event { }
```

Then we can send this event when we find out we are trapped like this:
```java
if (isPositionTrapped(currentBlockPosition)) {
    character.send(new CharacterTrappedEvent());
}
```

Consuming this is just as easy as hooking in to the `MovedEvent`.  To help hold the game logics, a component system called SnakeTournamentAuthoritySystem` can be created.
```java
@RegisterSystem
public class SnakeTournamentAuthoritySystem extends BaseComponentSystem {
    /**
     * Runs when the player is trapped
     * @param event      The event which will trigger the method
     * @param character  The character/player 
    */
    @ReceiveEvent
    public void onCharacterTrapped(CharacterTrappedEvent event, EntityRef character) {
    }
}
```

### Destroy the Player

When the situation where the player is trapped arises, the game is over! 

To address this situation, we can destroy the player by dealing a huge amount of damage.

```java
    character.send(new DoDamageEvent(999)); //Damages the player so it dies
```

We can place this block of code in the `onCharacterTrapped(CharacterTrappedEvent event, EntityRef character)` method.


## Conclusion

Congratulations! You've built your first module for Terasology! We are excited to see what you can contribute to the world of Terasology. For additional information regarding developing modules, please check out our [wiki](https://github.com/MovingBlocks/Terasology/wiki)!