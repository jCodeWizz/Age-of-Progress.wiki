# Making a basic mod for Age of Progress (AoP)
***
AoP was made with modding in mind, so hopefully this will be an easy process for you! AoP mods are made in Java and shipped as jars. This tutorial will assume that you have atleast a somewhat basic understanding of Java and will not cover those. // add process of setting up modding environment here //. 

Now that you're all setup let's start with making a mod. The most basic mod of all will need 2 things, a mod.info file and a Main class, let's start with the first!

### Creating a mod.info file
This file will contain basic information about your mod. It has 2 attributes you should fill in and 4 you can leave empty:
```
main: mod.main.Main
version: 1.0
game-version: 1.0
description: A default mod that can be used as a template
mod-id: test-mod
dependencies:
```
* The `main:` attribute is the most emportant one. This should point to the Main class of your mod.
* The `version:` and `game-version:` attributes are both optional but can be handy if other mod devs want to extend your mod for example.
* The `description:` attribute is used to display your mod in game and is optional, but highly recommended!
* The `mod-id:` attribute is also very important. This should be unique for every mod since it is used as an identifier. The game will warn if there are duplicate mod-ids
* The `dependencies:` attribute can also be left empty. If your mod has a dependency on other mods being loaded first, you can put their `mod-id` here. This will ensure that their `JavaMod.start()` method is called before yours. (Note that the `JavaMod.register()` method does not (and thus should not) depend on this) If your mod has multiple dependencies, seperate them by a comma:
```
dependencies: test-mod1,test-2
```

This `mod.info` file should be located in the root folder of your jar/project. Now that you have your `mod.info` file ready, let's start with Java!
***
### Creating the Main class
Create a normal class somewhere in your project. For this tutorial I'll create a class called `Main` in the package `mod.main`. Now that I know where my Main class is, I'll add this information the `mod.info` file. `main: mod.main.Main` (So basically package + class). Now that we did this, we can continue coding.

Make sure your Main class extends `JavaMod`:
```
public class Main extends JavaMod
```
Your IDE should now show some errors, since you should override some of the methods from `JavaMod`. There are 4 methods that you should override. Your IDE might have automatically done this for you. If not, you can do it manually by copying this:
```
@Override
public void onRegister() {
    // register events, tiles & gameobjects
}

@Override
public void onStart() {
    // called after register and accounts for dependencies
}
	
@Override
public void onStop() {
    // called when the game is closed
}

@Override
public void update(float dt) {
    // called every game tick (before rendering)
}
```
To test that everything is loading properly, put a print statement in any of these methods. (Note that `onStop()` will only be called after the game is closed). I'll put mine in the `onStart()` method like this:
```
@Override
public void onStart() {
   Logger.log("Mod started!");
}
```
Now that your mod is finished, check your `mod.info` again and make sure that your `main:` attribute is set correctly and that your `mod-id:` attribute is set to something unique! If you're sure everything is correct, export your mod as a `.jar` file and put it in the mod folder of AoP.

After booting up the game, check the console for your message. If it showed up, congratz! You just made your first AoP mod and can continue to the next chapters for more complicated stuff. If it didn't show up, check if you didn't skip any of the previous steps, every single one is important.

(If you need some extra help you can always join the [discord](https://discord.gg/UFEEWqP98w)!)

# Registering and using events
***
AoP has a nice event system in place that will allow you to change the vanilla game. At the bottom of this part will be a lit of all the events, but first we will setup an event listener. Make sure that you followed the last tutorial and that you have a *working* basic mod. 

### Setting up our Event listener class
Create a new Java class, it can be called anything and can be anywhere in the project. I will name mine 'OnOpenWorldEvent'. This class should implement `EventListener (dev.codewizz.modding.events.EventListener)`. It should look something like this:
```
public class OnOpenWorldEvent implements EventListener
```
The `EventListener` interface doesn't contain any methods and is just used by AoP to identify event classes. So let's add an event to this one! There are 2 events that relate to opening a world in AoP: `CreateWorldEvent` and `LoadWorldEvent`. Let's first add `CreateWorldEvent`:
```
@EventCall
public void onCreateWorld(CreateWorldEvent e) {
    Logger.log("World created!");
}
```
Notice the `@EventCall` annotation. This is used by AoP to identify this as an event method. Without this annotation, it will not work. Also notice the `CreateWorldEvent` in the parameters of the method. This is also essential and any event method should always contain only an `dev.codewizz.modding.events.Event` object. Now I'll do the same for the `LoadWorldEvent` so that my class looks like this:
```
public class OnOpenWorldEvent implements EventListener {

    @EventCall
    public void onCreateWorld(CreateWorldEvent e) {
        Logger.log("World created!");
    }

    @EventCall
    public void onLoadWorld(LoadWorldEvent e) {
        Logger.log("World loaded!");
    }
]
```
With the `Event` objects that pass thru with the method we can modify what happens. We can use `e.getWorld()` to get access to the world that is loaded/created for example. Some events can even be cancelled by using `e.cancel()`. This isn't possible for the events that I used though. My event class is finished, but not functional yet! It has to be registered first.

### Registering events
***
Event listeners can be registered in the Main class of a mod using the `JavaMod.register()` method. (Note: you can register your Event listeners anywhere and anytime, but this is the recommended way) You'll only need one line to register your Event listener class:
```
Registers.registerEvent(ModInfo modinfo, EventListener listener);
```
Your Main class already has access to a `ModInfo` object called `info`. This object holds all the information in code that is also in your `mod.info` file. Pass this object in as your first parameter. The second parameter should be a new instance of your EventListener class. It should look like this:
```
@Override
public void register() {
    Registers.registerEvent(info, new OnOpenWorldEvent());
}
```
After doing this, your mod is ready to go!
### List of events
***
Cancellable Events:
* AddObjectEvent {GameObject object}
* SetTileEvent {Cell cell, Tile newTile}

Other Events:
* CreateSettlementEvent {Settlement settlement}
* CreateWorldEvent {World world}
* HermitJoinEvent {Hermit hermit, Settlement settlement}
* LoadWorldEvent {World world}
* RemoveObjectEvent {GameObject object}