File is currently labeled as screen_b.

Consists of screen_b.dart and uses variables and objects from the item_widget, item_model, and the player_guest.
The purposes of the store page are as follows:
* Allow for the purchase of selected items in the page
* Edit the inventory of the player upon successful purchase with the items or reject the purchase depending on the players points vs the carts total cost.

This file creates a store page consisting of a double variable to track the carts total cost (cartCost), a localized points variable the uses the points of the player_guest (pointsShop), and a list of ShopItem objects from the item_model.

A purchase button is placed underneath the displayed list of shop items on the screen along with a point counter. When clicked, the purchase will either accept or reject depending on the points remaining. If there are not enough, it displays an AlertDialog popup to inform the user of the rejected purchase and reason. If accepted, the purchase will do the following:
* Add up the price of all the currently selected items on the screen (According to the _selectedItems variable from item_widget).
* Convert the ShopItems to new objects from the item_model class according to their ShopItem.type value.
* * ShopItem.type is a variable ranging from 1-3. Arbitrarily: 1 = Food, 2 = Clothes, 3 = Toys.
*  Store the items in corresponding lists according to their object type
* Decrease the players total points according to the total cartCost.


