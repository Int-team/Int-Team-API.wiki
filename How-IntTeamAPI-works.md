## Basic principles
The API is a collection of various different functionalities, ranging from 'game changing concept' to '10 hours spent on preventing 10 minutes of work'

Because it has a lot of different stuff, it is divided into **modules**, thus making it... modular. However, it is important to note that some modules are dependant on other modules.

## Summary of all modules (Read specific module documentation for specific usage details)
* IntAPI (No Dependencies)
  
  It is the base module that will never be dependent on other modules. It contains a lot of miscellaneous features that don't fit into any category nicely, or general features that shouldn't be subdivided into more modules. Module amount must be perfectly balanced, as all things should be.

* Chemistry Plus (Dependencies: IntAPI)

  Chemistry Plus is a module revolving around liquid containers. Its main feature is **LiquidReaction()** which allows you to easily add custom liquid mixes (your own mystery liquids!), but it has some other slightly more niche features as well.

* Texture Plus (Dependencies: IntAPI)
  
  Texture Plus is a module revolving around sprites and textures. It adds methods that makes manipulating them easier. One of them is **CreateLightSprite()**, a highly dynamic method for creating all types of glowing sprites.

* Creation Plus (No Dependencies)

  Creation Plus is a module mostly comprised of niche functions that make adding stuff like Joints a little bit easier. The only really notable feature is **Spawn()** and **SpawnThroughItem()**, which allows you to easily spawn in different items in either global or local space depending on what you need.

* Armor Plus (Dependencies: IntAPI, Creation Plus, Spawnable Asset Plus)
  Armor Plus is revamp of the [Functional Armor Mod](https://steamcommunity.com/sharedfiles/filedetails/?id=2194511729) by weirdo that fixes most of its issues, mainly the issue of saving/copying not working properly, and also expands on it by adding some more cool customization features. 

* Power Plus (Dependencies: Limb Plus)

  Power Plus is a leightweight power API which makes the process of adding powers to humans/androids a little easier. This module was mostly created with the intention of it being used for Human Tiers: Reborn. 

* Limb Plus
  
  Limb Plus is a leightweight module that mostly adds 2 things: Limb regeneration methods and limb finding methods. With the latter you can get access to any specific limb even from CirculationBehaviour, which can be quite handy for specific use cases

* Spawnable Asset Plus (Dependencies: IntAPI.cs)

  My magnum opus of PPG modding. This module allows you to create fully functional (meaning that they can be copied and saved properly) item instances almost the same way as but also disconnected from the regular **ModAPI.Register()** method, meaning that they cannot be spawned in via the catalog, but instead, must be spawned with a method that is also provided in this module.