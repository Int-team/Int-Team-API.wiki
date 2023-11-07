## Installing
To install the API, first download the repository files. If you do not know, here is how to do it:
![image](https://github.com/Int-team/Int-Team-API/assets/97812916/84b5e52d-50fd-474f-bd57-ebd5614b86e1)

Once you have done that, put the files you need (or the entire folder) inside your mod's folder. Once you've done that, add the file path to mod.json (In case you need further reading on how to mod (idk who is downloading this), [here is the official modding wiki.](https://www.studiominus.nl/ppg-modding/index.html).

## Usage
There is one more setup step and some additional info you need to know to work with the API properly:

### Importing the API
All API files are within the same namespace called **IntTeamAPI**. To use the API correctly, you must import this namespace first. All this means is that you just need to add this one line to the beginning of every file
```cs
using UnityEngine;
using System;
using System.Collections;
using System.Collections.Generic;
using System.Linq;
//Whatever other crazy stuff you have here
using IntTeamAPI;
```

### Methods (and some classes too)
Most modules (excluding Armor Plus, Power Plus and SpawnableAsset Plus) have only 1 main public static class that contains all of its methods (and a class or two in some cases), meaning that there are two types of methods:

#### Static methods
Those are regular methods. They make up the majority of methods in the API. Here is an example of one and how to call it:
```cs
//Found in public static class IntAPI
public static bool IsFirstSpawn(GameObject gameObject)
{
    if (gameObject.HasComponent<OnFirstSpawn>())
        return false;
    gameObject.AddComponent<OnFirstSpawn>();
    return true;
}

IntAPI.IsFirstSpawn(gameObject);
```

#### Expansion methods
Expansion are special methods that act as if they were a part of the 1st variable's type (whether MyClass or string) all along, which makes these methods easier to use. Here is an example:
```cs
//Found in public static class LimbPlus
public static LimbBehaviour FindLimb(this LimbBehaviour person, LimbTypes limbType)
{
    return limb.Person.FindLimbComp<LimbBehaviour>(limbType);
}

limb.FindLimb(LimbTypes.UpperBody);
//LimbPlus.FindLimb(limb, LimbTypes.UpperBody);
//While this is also a valid way to use the method, it is less practical,
//which is why I advise you to use the 1st variant (the uncommented one)
```

### Classes and non-public methods/classes/variables
As I mentioned, there are a few esceptions to the main public static class rule, those being the Armor Plus, Power Plus and SpawnableAsset Plus. These modules are more class oriented than method oriented which is why that's the case.

There are also a few non-public methods, classes and variables in the API. All of them are not public either because there is no need for you to have access to them or you trying to use the method or mess with the variable would probably end with a disaster. Please do not make these public unless you know what you're doing.