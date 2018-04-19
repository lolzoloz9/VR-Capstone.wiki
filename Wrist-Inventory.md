# Description
Currently there are not a lot of inventory systems being implemented in a VR environment.  Games like Skyrim VR just take the existing menu system from the non-VR game and implement it as a floating menu in space that is clunky to navigate and not intuitive to the player.  We aimed to create a basic inventory system that feels natural to the player and fits in VR.  Our system allows the player to take objects in the world and physically place them into their inventory.  Items can be scrolled through by tapping buttons on either side of the display, but this could be changed to a swiping motion as well.  To acquire an item, you just need to reach into the inventory and pull the item back out.

# Scripts Used
Inventory_Swipe.cs
ButtonBehaviours.cs

# How to test
To bring up the inventory, hold the 'X' button on the left Touch Controller.  This brings up your portable inventory.  With your right hand, grab an object (red or blue cube) and place it in the inventory.  The item will be added and a representation of the item will be displayed.  You can repeat this step to add more items, or reach into the center of the inventory with an open hand to bring the displayed item back into the world.  The item will remain relative to the player until they grab it.  Releasing 'Y' at any time will close the inventory.

# Possible Usage
We believe that this type of inventory could be used in any type of game that requires the player to collect items of interest or to carry around potions and weapons.  The interface could be replaced by something nicer, like a hologram being projected from a wristwatch or adding the ability to swipe between items instead of tapping a button.

# Advantages
There are several advantages to our approach.  The first is that it is very easy to see what items are in your inventory.  The visual aspect gives you a 3D representation of the item held in your inventory.  This way, by quickly tapping the inventory button, you can quickly identify what item is available to you in-game.  The second advantage is the intuitive nature of taking an item and putting it in and taking it out.  We expect to be able to do this since that is how real like 'inventories' like backpacks and bags function.  This means its easy to communicate how to use the inventory and there is almost no learning curve to it.

# Disadvantages
The main disadvantage to our approach is that it is difficult to portray a large number of items.  RPGs typically have many items you collect over the course of a game.  Our current system would have difficulty displaying all of these items, and so it is better suited to situations where the number of items you hold is limited.  Having some sort of category option may help with this, categorizing what is displayed by parameters in each object.  Another disadvantage currently is with holding and displaying multiple of the same item.  Currently no items stack in our inventory system.  This could be changed however by modifying the data structure to be a key:value system with the key being the object, and the value being the number of items held.