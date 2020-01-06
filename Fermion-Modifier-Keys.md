### What is it?

Mod Keys lets you check the state of Shift/Control/Alt/Windows modifier keys on the server, similar to the way you can inspect `Player.isSneaking()`.  (On a Mac, it's Shift/Control/Option/Command.)

This is often less hassle than creating and sending a custom packet from the client, especially when you're trying to modify some vanilla behavior like block placement.

Previous versions simply exposed these keys directly (and they are still available) but that did not allow players to customize which modifier key is used for a given function.

Versions 1.5 and later offer the player a configuration file/screen to change which keys are used as primary/secondary/tertiary modifiers.  Mod authors should generally reference these semantic modifiers instead of specific keys unless there is a compelling reason to fix modifier functions to specific keys. 

The mod is small and has no external dependencies other than the Fabric API itself.

### Using

The API surface consists of a single class: `ModKeys` and there are only three non-deprecated methods, which are used like so: 

```java
if(ModKeys.isPrimaryPressed(player) {
    // Do the thing that should be done when primary modifier key is held down
}
```

See the [README](https://github.com/grondag/fermion/blob/master/README.md) for dependency setup.