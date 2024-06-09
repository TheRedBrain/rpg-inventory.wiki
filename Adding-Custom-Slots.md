# Adding custom slots

Additional useful information:\
[Trinkets Data Formats](https://github.com/emilyploszaj/trinkets/wiki/Trinkets-Data-Formats)\
[Data Packs](https://minecraft.wiki/w/Data_pack)

RPG Inventory uses Trinkets to add several new equipment slots. Unlike the vanilla Trinkets mod, RPG Inventory was initially not designed to support additional slots. However due to popular request, support for additional slots (extra slots) was added.

However there are some differences/limitations.

- each "extra slot" needs its own group

- group order should be either 0 (the default) or greater than 18

- group id should be -1 (the default). Groups with other ids will be ignored

Extra slots will be displayed on the right side of the inventory. 

# Customizing existing slots

The positions of RPG Inventories existing slots are controlled by the server config.

The existing slots can be overridden or customized using a data pack. Note that the group and slot names of the existing slots are referenced by the mod, which means that replacing them may lead to unexpected behaviour.

# Additional implementation details

Slot Groups with order = 18 are not directly accessible by the player. However they are indirectly interacted with using key binds.

RPG Inventory uses the group order to reliably determine the ids of its slots. (The id is used by the screen handler to identify a slot), which is the reason each slot has to be in a separate group.