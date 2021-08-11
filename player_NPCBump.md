* [Variable Function List](Variable-Function-List)

---

## Syntax

`player_NPCBump_<NPC Variable Name>`

---

## Description

Gets the variable value of the NPC the player last bumped or ran into. 

---

## Variable List

* **player\_NPCBump\_Angle**: Displays the angle for the NPC that Angel uses to calculate their rotation.
* **player\_NPCBump\_Angle2**: Displays the upward and downward angle for an NPC that is only used for vehicles.
* **player\_NPCBump\_DeathTime**: Displays the time since the NPC died, if the NPC hasn't died since reloading the property the value will match server\_time.
* **player\_NPCBump\_DetectedSomeone**: Displays 0 if the NPC hasn't detected anyone and 1 when it has. Note that this is an internal value used in the conversation system and it doesn't go back to zero normally! detecttime can be more useful than this one.
* **player\_NPCBump\_DetectTime**: Displays the time since a player was last detected. In VKs an NPC considers you detected if you're standing infront of it at the right distance (/setnpcdetectdistance). Interesting notes: If you're standing infront of an NPC with team ID 256 or the same team ID as you this value remains between 0 to 2 until you move away from its sight, after which the detecttime increases past 0-2. However if the NPC attacks you on sight (team ID 255 or any other) the time will always increase from when you entered combat. You can however use /setnpcattacktype \<NPC Index\> 26 on team ID 255 to make it replicate a team ID 256 NPC, just make sure you set the HP high if you don't want the NPC to die from hits.
* **player\_NPCBump\_FightTime**: Displays the time since the NPC last left combat or fought someone, if the NPC hasn't entered combat or fought someone since reloading the property the value will match server\_time.
* **player\_NPCBump\_Immunity**: Displays the immunity of the NPC.
* **player\_NPCBump\_Index**: Displays the index of the NPC. Kinda pointless in this context but in player\_npcshot\_index or player\_npcbump\_index it can be useful see /playervariables for that.
* **player\_NPCBump\_IsFighting**: Displays 0 if the NPC isn't fighting anyone and 1 when it is fighting someone.
* **player\_NPCBump\_Health**: Displays the current health of the NPC.
* **player\_NPCBump\_Model**: Displays the model of the NPC.
* **player\_NPCBump\_Name**: Displays the current name of the NPC.
* **player\_NPCBump\_RespawnTime**: Displays the respawntime of the NPC.
* **player\_NPCBump\_Speed**: Displays the speed of the NPC in relation to how many miliseconds (1000*seconds) it takes for him/her to reach her destination.
* **player\_NPCBump\_TeamID**: Displays the team ID of the NPC.
* **player\_NPCBump\_Target**: Displays the name of the player the NPC is targetting. If he is not fighting it displays NO\_VALUE.
* **player\_NPCBump\_Pos\_\<x, y, z\>**: Displays the position of the NPC in x, y, z. Note that when an NPC is walking to a checkpoint his position of will be that of the checkpoint.

---

## Display
Displaying the variable using a [Message Pickup](Property-Commands#message-pickups).

`/addmsgpickup`

---


## Condition Examples
Adding Condition using [/changepickupcondition](/changepickupcondition).

A condition that ... to enter the pickup with index <Pickup Index>.

`/changepickupcondition <Pickup Index> `