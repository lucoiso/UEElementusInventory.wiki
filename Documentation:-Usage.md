# Items Management

## Accessing editor tools

![image](https://user-images.githubusercontent.com/77353979/201489929-b0c03a05-f6a0-453a-b238-727e5f4dea17.png)

## Creating Items

You can use either the UDataAsset creation by selecting UElementusItemData primary asset type or using the Elementus Item Creator window to create new items:

![image](https://user-images.githubusercontent.com/77353979/201488886-4112afca-378a-4b52-afcc-2582c525bffa.png)

⚠️ Item ID must be unique!

## Viewing and managing the items in Editor

There's a custom window to view and manage the created items in editor where you can filter and order all items that you created in registered directories:

![image](https://user-images.githubusercontent.com/77353979/201488982-88c741c7-5b6a-40ae-a337-57bc3e0f8596.png)

# Actors & Components

## Elementus Inventory Package
This actor class is a representation of item packages that you can find in the map. For example: A chest container.
In [Project Elementus](https://github.com/lucoiso/UEProject_Elementus) we're using some interactable cubes that contains potions and weapons inside it. When the player interacts with the cube, a widget containing both player and package inventories to perform a trade between them:

![image](https://user-images.githubusercontent.com/77353979/201489163-322dc882-002b-485b-8b96-daf6c348f8e4.png)

![image](https://user-images.githubusercontent.com/77353979/201489170-d497e1c2-25ba-4327-b42f-ac42795051e2.png)

## Elementus Inventory Component

An UActorComponent that can be added to actors to add and manage the inventory of the component owner. The Elementus Inventory Package have a Elementus Inventory Component inside it to manage the items that the package contains. It's essential to handle the item datas and perform the trade between components.

When you add this component to an actor, you now have the possibility to add items directly in the class, by setting the item Id, quantity and tags:

![image](https://user-images.githubusercontent.com/77353979/201489295-368ad506-c0e7-492a-9dca-99982a7babd3.png)

And also, you have the possibility to bind functions to existing delegates of the inventory component, useful to update widgets and perform other tasks:

![image](https://user-images.githubusercontent.com/77353979/201489408-1d1aadec-4c53-482a-8538-dffeafd20d76.png)
.h

All functions have comments!

![image](https://user-images.githubusercontent.com/77353979/202873643-1ab735b6-48bb-4962-8205-6d225763bb08.png)

## Helper Functions Library

There are some helper functions exposed to blueprints to assist the dev work with this plugin, avoid the needs to add a lot of calls to load a determined item or to check if a specific data is valid or not:

![image](https://user-images.githubusercontent.com/77353979/201489500-ac44a23d-3a97-4de4-97dc-3d670eed0560.png)

> In C++, all functions have comments about what they do:
> https://github.com/lucoiso/UEElementusInventory/blob/main/Source/ElementusInventory/Public/ElementusInventoryFunctions
