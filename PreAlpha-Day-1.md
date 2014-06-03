First we create the module from the command line of your Terasology project folder
`gradlew createModuleSnakeTournament`
This will create the folder structure you need to get started creating a module.

Then, we need to create the project file for intellij using:
`gradlew idea`

First we are going to create the system that spawns blocks in the world behind the player's character.  We do this by creating a component system that listens to all the movement events from all the characters and places a block in the world once they leave a block.

Create a class org.terasology.snakeTournament.systems.BlockTrailAuthoritySystem.  We will extend the provided convenience class BaseComponentSystem which gives us the underlying plumbing for free. 
We also need to decorate this class with the `@RegisterSystem` so that the game engine knows to load this with the other game mechanisms.
```java
@RegisterSystem
public class BlockTrailAuthoritySystem extends BaseComponentSystem {
}
```

Now we are ready to hook in to the moved event for characters in the game so that we can spawn blocks behind them. 
