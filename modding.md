# Modding Age of Progress (AoP)
***
AoP was made with modding in mind, so hopefully this will be an easy process for you! AoP mods are made in Java and shipped as jars. This tutorial will assume that you have atleast a somewhat basic understanding of Java and will not cover those. // add process of setting up modding environment here //. 

Now that you're all setup let's start with making a mod. The most basic mod of all will need 2 things, a mod.info file and a Main class, let's start with the first!

### Creating a mod.info file:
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
## Coding your AoP mod
### Creating the Main class.

