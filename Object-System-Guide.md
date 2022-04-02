# Disclaimer

Before you read this guide please read through the [Property Guide](Property-System-Guide) if you haven't done so already. This guy is intended both for beginners and people who are familiar with the object system. If you are a beginner

----

## Introduction

The object system is a system that lets editors and owners place objects and build maps inside a property. There are up to 6000 object models from the original game to choose from plus an additional 50-100 custom-made for the server. You can place 200 objects in your property by default and upgrade this limit up to 400 objects later on. 

----

## Objects

Each object in a property has two IDs: **Model ID** and **Index**. The **model ID** is the ID for the model of the object from 1 to 6100, which is used for command that creates objects described in later sections. The **index** is a unique number assigned to each object you create in your property starting from 0 to 200/400

----

## Creating objects

Objects can be created using the command:

**/addobject \<1-2\> \<Model ID\>**

**\<1-2\>** is used to define how the command first places the objects when you create it. By default, you can just use the value 2. 

**\<Model ID\>** is the model ID of the object. How to find model IDs can be found [here](Object-System-Guide#Finding-Model-IDs), but if you are new it's recommended to read it later. 

An example of the command is as follows:

**/addobject 2 303**


----
## Editing an object

To edit your selected object there are multiple actions you can perform. The actions are listed below and can also be found in-game by typing **/editingkeys**. If nothing happens when you press the keys make sure num-lock is disabled on your keyboard and that your object is correctly [selected ](Object-System-Guide#Selecting-an-already-existing-object).  

| Action  | Description                                                                                                                                                                                                     |
|---------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Move   | Press **F1** and use the **up**, **down**, **right**, and **left** keys to move the object to the side. <br /> <br />Press **F2** and use the **up** and **down** keys to move the object up and down.           |
| Rotate | Press **F3** and use the **NUM7** and **NUM9** or **R** and **H** keys to rotate the object to its side. You can also use the **up**, **down**, **right**, and **left** keys to rotate the object in other ways. |
| Save   | Press **P** to save the object at its current rotation and position.                                                                                                                                                                                  |
| Copy   | Press **L** to save the object.                                                                                                                                                                                  |
| Sensitivity  | Press **Num2**, **Num8** or use /sense to adjust object move/rotation sensitivity.                                                                                                                                                                      |
| Delete | Press **Delete** to delete the object.                                                                                                                                                                           |

You can also type **/wasd** in-game to change the controls from the **up**, **down**, **right** and **left** keys to **w**, **a**, **s** and **d** keys. The command **/arrows** can also be typed to revert back to the original keys if you type **/wasd**. 

After your object is placed make sure to save it by pressing **P** and then if a message comes up the object is saved you can do **/propedit** to exit editing mode if you have no other objects to edit. 

## Selecting an already existing object

If you want to edit an object again or if you somehow de-selected it by mistake, you have to first select it before you can edit it. There are two methods to do so. 

If your **object is solid**, meaning that if you shoot it your shots do not go through it. You can select the object again by shooting it. If you do not see a message saying the object is selected please use **/propedit** to enter editing mode first. 

If your **object is not solid**, meaning that if you shoot it your shots go through the object. You have to select it using the command:

**/objectselect \<Object index\>**

The object index can be found using the command:

**/findobjects \<Distance\>**

It displays a list of the object indexes and models in the distance you specify. What you have to do is to use /objectselect on all of indexes in the list. If you don't find it, try increasing the distance. Finding an object like this can be hard but there is no other way to do it. 

Examples of what you can try out are to go as close to the middle of the object as possible and type:

**/findobjects 5**

**/findobjects 10**

**/findobjects 20**

...

**/findobjects 100**

for each command check if you found the right object index with /objectselect. 


----

## Selecting multiple objects
It is possible to select multiple objects at once. It is recommended you do this if you for example have built a house using 3-20 objects and you want to move it all slightly to the side. 

To do this you first have to enter editing mode and type **/osm** to enable the selection of multiple objects. To select multiple objects you simply shoot an object once to select it and twice to de-select it. It is important you pay attention to the messages. This command requires there to be a main object, which is the first object you shoot. If you de-select the first object, you have to either shoot the same first object again or another object to select it as the main object. 

----

## Finding Model IDs

To find out the model IDs of the objects we want there are multiple ways to do so. Which methods to use depends on the person, use whichever is most convenient to you. Some ways to find models are listed below.
* **/opm true** is a command that will display the model ID of map objects you shot in-game. Simply walk around or teleport to locations around the map, shoot objects you want to use in your property, and collect their model ID. Please note that model IDs of objects you can't shoot or that can be destroyed by the players, might not be possible to obtain through this command. 
* **/infmodelsearch** is a command that lets you search for objects specific objects by name. For example _/infmodelsearch door_ will give you a list of door objects. However, it is not perfect and might not give you the result you desire. 
* **[VCMP Official wiki](http://wiki.thijn.ovh/index.php?title=Pickup_Models)** lists about 100-150 common model IDs with an attached picture for each one. It can be very useful to use together with the /opm command. Unfortunately, it does not cover all 6000 objects.  
* **[VKs Object List](https://vkserver.forumotion.com/t1682-object-ids)** lists about 3000 objects and has some categories of objects like doors, interiors, walls, etc. However, It is incomplete but can still be helpful to find certain objects. 
* **Map Editors** are programs that you can download to the computer that lets you view all the object models of the game. One example is [KED](https://www.gtagarage.com/mods/show.php?id=8322) but there are many other editors you can find through google. 


----

## Upgrading the object limit

By default, the object limit of a property is 200 objects. You can upgrade it by up to 400 objects by playing **/rewards** or by purchasing the upgrades at the **/zone**. In the zone, you can type **/buyobjectupgrade** to purchase 5 additional objects for 250 K. 

----

## More Object related commands

For more object-related commands check: [Object commands](Property-Commands#object-commands)
