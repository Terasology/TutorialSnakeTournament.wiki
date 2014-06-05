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
    character.send(new DoDamageEvent(999));
```