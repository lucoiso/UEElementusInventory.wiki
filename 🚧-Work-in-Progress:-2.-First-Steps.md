# Asset Manager
## [About](https://github.com/lucoiso/UEElementusInventory/wiki/%F0%9F%9A%A7-Work-in-Progress:-1.-Related-Knowledge#asset-manager)
A useful tool to manage asset data. This system is capable of categorize and query assets to asynchronously load and unload items at runtime when it's needed. The Asset Manager is a unique object, a singleton that exists in the Editor and packaged projects.

You'll be using the Asset Manager to load/unload soft references.

## Configuration
Before starting using the plugin, you'll need to setup Asset Manager to work with the item datas:

1. Go to Project Settings -> Game -> Asset Manager
2. Create a new entry on Primary Asset Types to Scan
3. Set Primary Asset Type to: ElementusInventory_ItemData
4. Set Asset Base Class to: ElementusItemData
5. Add Directories for each folder that will contain item datas in your project's content
6. Expand Rules and set Cook Rule to Always Cook

## Example
![image](https://user-images.githubusercontent.com/77353979/217289227-10e4d2d1-7a24-4a6c-973c-21faa932960d.png)

# Plugin's Tools
![image](https://user-images.githubusercontent.com/77353979/217289453-14069224-c106-4744-afb0-8b39f8f2f4fd.png)

## About
This plugin adds 2 editor tools to assist the items management while developing a project.

## Item Creator
![image](https://user-images.githubusercontent.com/77353979/217289627-e666abd4-83ae-4c4d-b905-e0031c0595a5.png)

This tool allows the user to create new Item Data in the target directory. The Asset Folder value is related to the directories added in the Asset Manager settings page (Item 5 of [Configuration Steps](https://github.com/lucoiso/UEElementusInventory/wiki/%F0%9F%9A%A7-Work-in-Progress%3A-2.-First-Steps/_edit#configuration)).

Note: Item ID must be unique! This ID will be used by the plugin to load the items using the Asset Manager.

## Items Manager
![image](https://user-images.githubusercontent.com/77353979/217290264-a69b06c7-52e2-431c-9d60-410ccd5f11b5.png)

A custom window to view, search, filter and manage the existing item datas directly in Editor. This window contains a table listing all items in the registered directories ((Item 5 of [Configuration Steps](https://github.com/lucoiso/UEElementusInventory/wiki/%F0%9F%9A%A7-Work-in-Progress%3A-2.-First-Steps/_edit#configuration)), allowing the developer to check the member values of each item.