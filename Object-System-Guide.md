# Disclaimer

Before you read this guide please read through the [Property Guide](Property-System-Guide) if you haven't done so already.

----

## Introduction

The object system is a system that lets editors and owners place objects and build maps inside a property. There are up to 6000 object models from the original game to choose from plus an additional 50-100 custom-made for the server. You can place 200 objects in your property by default and upgrade this limit up to 400 objects later on. 

----

## Objects

Each object in a property has two IDs: **Model ID** and **Index**. The **model ID** is the ID for the model of the object from 1 to 6100, which is used for command that creates objects described in later sections. The **index** is a unique number assigned to each object you create in your property starting from 0 to 200/400

----


## Using the w, a, d, s keys


----

## Creating objects

Objects can be created using the command:

**/addobject \<1-2\> \<Model ID\>**

**\<1-2\>** is used to define how the command first places the objects when you create it. By default, you can just use the value 2. 

**\<Model ID\>** is the model ID of the object. You can find models [here](Object-System-Guide#Finding-Model-IDs).

Objects created with this command will be placed near the player typing it. An example of the command is as follows:

**/addobject 2 303**

----

## Selecting an object

In order to edit an object's position, rotation and to perform other actions, the object has to be first selected. If you type **/addobject** the object you created will be selected automatically for you. But if you want to select another object simply shoot at it. If you see a message saying the object is selected you can move on to the next step. Otherwise, If you see no message saying the object is selected type **/propedit** to enter editing mode and then shoot the object again. 

----
## Editing an object

To edit your selected object the following actions can be performed. 

| Action  | Description                                                                                                                                                                                                     |
|---------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Move   | Press **F1** and use the **up**, **down**, **right**, and **left** keys to move the object to the side. <br /> <br />Press **F2** and use the **up** and **down** keys to move the object up and down.           |
| Rotate | Press **F3** and use the **NUM7** and **NUM9** or **R** and **H** keys to rotate the object to its side. You can also use the **up**, **down**, **right**, and **left** keys to rotate the object in other ways. |
| Save   | Press **P** to save the object at its current rotation and position.                                                                                                                                                                                  |
| Copy   | Press **L** to save the object.                                                                                                                                                                                  |
| Delete | Press **Delete** to delete the object.                                                                                                                                                                           |



## Finding Model IDs

To find out the model IDs of the objects we want there are multiple ways to do so. Which to use depends on the person, use whichever is most convenient to you. Some ways to find models are listed below.
* **/opm true** is a command that will display the model ID of map objects you shot in-game. Simply walk around or teleport to locations around the map, shoot objects you want to use in your property, and collect their model ID. Please note that model IDs of objects you can't shoot or that can be destroyed by the players, might not be possible to obtain through this command. 
* **/infmodelsearch** is a command that lets you search for objects specific objects by name. For example _/infmodelsearch door_ will give you a list of door objects. However, it is not perfect and might not give you the result you desire. 
* **[VCMP Official wiki](http://wiki.thijn.ovh/index.php?title=Pickup_Models)** lists about 100-150 common model IDs with an attached picture for each one. It can be very useful to use together with the /opm command. Unfortunately, it does not cover all 6000 objects.  
* **[VKs Object List](https://vkserver.forumotion.com/t1682-object-ids)** lists about 3000 objects and has some categories of objects like doors, interiors, walls, etc. However, It is incomplete but can still be helpful to find certain objects. 
* **Map Editors** are programs that you can download to the computer that lets you view all the object models of the game. One example is [KED](https://www.gtagarage.com/mods/show.php?id=8322) but there are many other editors you can find through google. 


----





# Editing an object

After creating objects you are able to move, rotate, copy and delete them

After creating or selecting an already existing object you can delete, move or rotate your object. The keys to doing so can be found using the command:

**/editingkeys**

sensitivity. 


in-game or by following this guide. 



To edit the position and rotation of the object the following keys are used.




# Selecting an object

To edit the position and rotation of the object it needs to first be selected while in editing mode. If you created the object using **/addobject \<1-2\> \<Model ID\>** it will by default already be selected.

However, if you exit the property, exit editing mode, or want to edit another object, then you need to select the object. Objects are selected by entering editing mode and then shooting the object **/propedit** (make sure the message says that you entered editing mode, since the same command is used for exiting editing mode as well)

 it is only the players who are in editing mode and who are currently selecting the object that can 

 Everyone who selects an object is able to move, rotate and delete the object. 



