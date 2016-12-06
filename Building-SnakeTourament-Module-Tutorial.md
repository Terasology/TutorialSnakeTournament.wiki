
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