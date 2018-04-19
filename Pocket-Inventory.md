# Description
The idea behind the Pocket Inventory was to create an object that can be used as a single-item pouch.  This Container can only contain one particular item at a time, but it can hold many of that one item.  In our minds, we thought this would be a cool idea as a money pouch, or to store potions.  The functionality is similar to the Wrist Inventory, allowing you to physically place an item inside the Pocket Inventory and reach into it to pull one of the items back out.  Once all items have been removed, a new item can be placed inside.

# Scripts Used
PocketInv.cs

# How to test
To test the inventory, grab the jar with your left and and walk over to a colored cube.  Grab the cube with your right and and place the cube in the jar while still holding the jar. This will add the item to the jar. You must be holding the jar in your left hand to either take items out or put items in. If you try to put an item in the inventory that is not the same as what is inside, nothing will happen and the object does not interact.  Placing an open hand inside the jar will bring out one item.

# Possible Usage
We think something like this jar could be really cool as a money pouch in game.  Imagine needing to pay for something at an in-game shop, and having to take out your money pouch and physically handing coins over to the shopkeep.  It could also be used to store a certain kind of potion.  The use cases are limited but we think it could provide a cool context for certain actions.

# Advantages
The main advantage to this inventory system is the physicality involved in interacting with the item.  It feels immersive to have to take out something and fill it it up or take something out that you need.  The model could even be updated to show the amount left of an item inside.

# Disadvantages
The disadvantage of this system is its bulkiness.  Having to carry around multiple containers of various contents could be annoying to the player, and something like the wrist inventory could be more useful there.  In addition, currently its difficult to tell what is in the container and how much, but these could be fixed with visual indicators like the size of the model or some sort of visual representation of the object inside.