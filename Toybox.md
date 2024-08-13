File is currently labeled as screen_c.

This page is meant to achieve the following:
* Allow the player to view their currently owned toys.
* Allow the player to support their pet by giving the pet toys to play with.

The page consist of a grid that contains items from the privateToyBox and uses the item_widget for selecting items. A play button is located at the bottom of the page to give the pet their toys.

The page achieves its goals through the following:
* iterates through the selected items when the play button is presssed.
  * The pets hunger and energy is checked in order to determine if they can be played with. If insufficient, a popup image will inform the user.
    * Assuming the pet is able, the durability of the toy will decrease and the pets happiness and affection will increase while energy decreases. Counting on the compatability of the pet and toy, determined by the pets type and toy type (petType and toyType being the same integer), these values will change in magnitude.

