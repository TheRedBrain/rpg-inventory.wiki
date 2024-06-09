# Adding custom slots

Note: This tutorial expects the reader to know the Trinkets data formats and how to create a simple data pack.

RPG Inventory uses Trinkets to add several new equipment slots. Unlike the vanilla Trinkets mod, RPG Inventory was initially not designed to support additional slots. However due to popular request, support for additional slots (extra slots) was added.

However there are some differences/limitations.

- each "extra slot" needs its own group

- group order should be either 0 (the default) or greater than 18

- group id should be -1 (the default). Groups with other ids will be ignored

# Customizing existing slots

The positions of 
RPG Inventory uses the group order to reliably determine the ids of its slots. (The id is used by the screen handler to identify a slot).
RPG Inventory currently does not implement the "active group" feature, where hovering over a slot may open more slots in the same group.

The 