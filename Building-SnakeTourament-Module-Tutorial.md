# Day One

Before starting, you may want to familiarize yourself with the getting started wiki pages on the Terasology github site.  
* [Developing Modules](https://github.com/MovingBlocks/Terasology/wiki/Developing-Modules)

Please get the Terasology source and plunk it on your hard drive somewhere. For more information on how to do so, please refer to the [Preparing an Engine Workspace] (https://github.com/MovingBlocks/Terasology/wiki/Preparing-an-Engine-Workspace) guide

To create your new module via the command line of your Terasology project folder, run `gradlew createModuleSnakeTournament` (UNIX OS) or `./gradlew createModuleSnakeTournament` (Windows OS). This will create the folder structure you need to get started creating a module.

Then, we need to create the project file for IntelliJ using:
`gradlew idea` (UNIX OS) or `./gradlew idea` (Windows OS). To open the file in IntelliJ, run IntelliJ, selected 'Open,' then open the 'Terasology.ipr' file, which will be located in your Terasology folder (where you saved your Terasology source).

We are going to create the system that spawns blocks in the world behind the player's character.  We do this by creating a component system that listens to all the movement events from all the characters and places a block in the world once they leave a block.

Create a class org.terasology.snakeTournament.systems.BlockTrailAuthoritySystem.  We will extend the provided convenience class BaseComponentSystem which gives us the underlying plumbing for free. 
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

# Day Two

Today we are going to do more with events.  We are going to send and consume our own event.

But first, let us create a scenario.  We want to be able to determine when a player gets trapped between blocks and can no longer move (thus creating our snake game lose condition).  To do this, we need to add some logic that can check each of the horizontal sides of the player, and determine if they are all not air.

I came up with something like this...
```java
private boolean isPositionTrapped(Vector3i position) {
    // check to see if all adjacent blocks are not air
    int surroundedSideCount = 0;
    for (Side side : Side.horizontalSides()) {
        Vector3i adjacentBlockPosition = side.getAdjacentPos(position);
        if (worldProvider.getBlock(adjacentBlockPosition) != BlockManager.getAir()) {
            surroundedSideCount++;
        }
    }
    return surroundedSideCount == 4;
}
```
Here we are looping through each horizontal side, as made convenient from the Terasology API. And then comparing the current block (using the worldProvider) to air.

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

Easy right? 

Consuming this is just as easy as hooking in to the `MovedEvent`.  I created a general game component system to help hold this kind of game logic stuff called `SnakeTournamentAuthoritySystem`.
```java
@RegisterSystem
public class SnakeTournamentAuthoritySystem extends BaseComponentSystem {
    @ReceiveEvent
    public void onCharacterTrapped(CharacterTrappedEvent event, EntityRef character) {
    }
}
```

And what should we do when the player gets trapped?  Well, annihilate them of course!

```java
    character.send(new DoDamageEvent(999)); //Damages the player so it dies
```
