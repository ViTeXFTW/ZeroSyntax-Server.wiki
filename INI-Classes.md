# Introduction

## **What is a Class in Map.ini context?**  
My definition: A top level block that incapsulates a general block of code which creates a core game entity. An example of this could be an Object class (Units, Structures, some Weapon Projectiles, etc), FXLists (Visual effects), AudioEvents (Playing/manipulating audio files) and many more.  

## **What are we doing?**
In its essence this is what we as map.ini coders tries to manipulate into essentially modding the game on a per map basis. This opens up a lot of possibilities for us to make our maps stand out more, balance units/factions, remove units/structures or add new units/structures.  

Unfortunately, this is not a way to mod the game. So therefore there are some (maybe a lot) of limitations that we can't implement easily or at all. An example of this is Projectile Weapons. A lot of units have shells they fire as their weapon. And unfortunately is not possible to add a new weapon that uses an object as a projectile. There are ways around this, by salvaging other weapons for out purpose, but this can become complicated quickly. 

***
# Setup map.ini

This is relatively easy. Once you have created a map in WB (WorldBuilder) you can go to the map folder and create a text file and save it with the name `map` and extension `ini`: `Map.ini`  

This is the file where all code will have to reside.  
It is also possible to create a file called `solo.ini`, but this is out of the scope of this wiki as they behave almost exactly the same way. 

***
# Object Class
Objects are the most common object, has the most functionality and therefore is also the most complex Class when editing INI. Objects are used everywhere also in places you might not expect.  
Object are what defines Units, Structures, (some) Weapons, General Powers, (Some) Upgrades, etc...  
Add the same time it is also a good place to start as it is easy to see its effect. 


All Units and Structures have a name in WorldBuilder, this corresponds to the object name in `ini`.  
If we want to add the upgrade `Composite Armor` to the `AmericaVehicleAvenger` we can add the following code:  
```ini
Object AmericaVehicleAvenger
  AddModule
    Behavior = MaxHealthUpgrade ModuleTag_09
      TriggeredBy   = Upgrade_AmericaCompositeArmor
      AddMaxHealth  = 100.0
      ChangeType    = ADD_CURRENT_HEALTH_TOO   ;Choices are PRESERVE_RATIO, ADD_CURRENT_HEALTH_TOO, and SAME_CURRENTHEALTH
    End
  End
End
```

As a bonus we can also add the UpgradeCameo beside the Unit image in the bottom left by adding this line:
```ini
Object AmericaVehicleAvenger
  UpgradeCameo5 = Upgrade_AmericaCompositeArmor
  AddModule
    Behavior = MaxHealthUpgrade ModuleTag_09
      TriggeredBy   = Upgrade_AmericaCompositeArmor
      AddMaxHealth  = 100.0
      ChangeType    = ADD_CURRENT_HEALTH_TOO   ;Choices are PRESERVE_RATIO, ADD_CURRENT_HEALTH_TOO, and SAME_CURRENTHEALTH
    End
  End
End
```

The order of this code does not matter. Later there will be cases where order matters, but anyways.  
Okay, so what did we do?  

Firstly you will notice that for accessing the Avenger object we have to first write `Object` to indicate that we are manipulating an object. Next the name of the object, this can be a new object or an existing as in this example. And lastly if we look at the indentations we can see that the whole Object is closed with the `End` keyword, indicating that we are done with the object.  

Next we are adding an `AddModule` block, when we are modifying objects in `map.ini` and more specifically object modules (like `MaxHealthUpgrade`) we need to incapsulate them in the `AddModule` block if we are adding a module or a `RemoveModule` tag (<- not block) when removing modules. Not that an `AddModule` block also ends with an `End` keyword. 

Lastly we can add the module. 







