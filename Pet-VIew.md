File is currently labeled as pet_view

The purpose of this file is to contain the Flame Game for viewing the pet object.

The pet object is viewed in multiple segments, each with their own sprite images. Each segments default and their variants are contained in a file that is named based off of the pets species (pet objects petSpecies variable). The segments are anchored around the legs, which are located on X and Y coordinates corresponding to their variable and size stored via doubles (legsX,legsY,spriteSize). These doubles are then fed into a Vector for each segment, with the other segments changing the legs X or Y coordinates as needed to appear attached.

Each segment is loaded separately onto the page with a background set according to the instantiation of the game object on corresponding pages. 

