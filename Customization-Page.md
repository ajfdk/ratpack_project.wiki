This page is currently labeled as screen_a.

The purpose of this page is as follows:
 * show the clothes that are currently available to the player 
* allow the equipping of said clothes onto the pet while viewing the changes.

A list containing all of the equipped clothes is imported from the players profile (activeClothes obtained from player_guest), along with a list containing their inventory. Finally a list of selected items is generated and uses the properties of the item_widget.

The page is constructed of a column, consisting of a container that instantiates an GameWidget instance of player_view and grid that displays the inventory items using item_widget and playerWardrobe lists for the available items. 

The flow of the actual equipping process once the customize button is pressed is as follows:
* iterate through each of the selected items in the list
  * determine the clothing type of each item and navigate to the proper if statment (using the clothingType integer of the Clothing item)
    * Determine if equipped piece of clothing in the corresponding spot of the activeClothes list is a default item or an actual item (real items are anything > -1)
      * if there is nothing currently equipped in that segment of the body, equip the article of clothes. Otherwise equip the clothing while putting the previously equipped clothes back into the wardrobe. While doing so, the sprite body part corresponding to the article of clothes should be updated with the proper image path assuming there is an image.

A button is also present at the bottom for unequipping all clothes and returning the sprite to a "naked" or default state.

