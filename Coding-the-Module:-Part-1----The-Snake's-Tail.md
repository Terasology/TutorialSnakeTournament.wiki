**If you do not understand what we're building, please refer to [Snake](https://en.wikipedia.org/wiki/Snake_(video_game)). In short, we are building a module which will allow players to simulate the game Snake in Terasology.**

**If you ever get lost as to how the code is supposed to look, feel free to check out the [GitHub]**(https://github.com/Terasology/SnakeTournament)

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
