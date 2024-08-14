File currently labeled as screen1

This page aims to show the player what food they currently own and allow for them to select and feed those items to their pet.

The page achieves its goals with the following:
* Creates a grid of item widgets (item_widget) in order to display items from the privatePantry. A button exists at the bottom to feed selected items to the pet
  * Before feeding the items to the pet, checks for if the pet is or would be too full for that food item depending on the pets current hunger and the food items hungerPoints (hunger must be < 100).
    * If the pet is too hungry, a popup image is displayed explaining that to the player.
    * Assuming the pet is hungry enough for the food item, the food item is checcked for compatability with the pet. This changes how much the pets happiness and affection increases. Hunger increases at the same rate regardless.
    * The item is then deleted from the players inventory and the grid entirely. 