# Inventory Component
Inventory Components are the inventory itself. This component is responsible to store and manage the inventory package.

## Adding the component
This component derives from UActorComponent and the addition is the same as described by Unreal Engine: https://docs.unrealengine.com/5.1/en-US/components-in-unreal-engine/

## Adding Items
To add items, you'll have some options:
* Using functions such as ```AddItems```  
* Manually adding via Editor  
![image](https://user-images.githubusercontent.com/77353979/232840248-07c93496-b4ad-4f5d-8ad4-211e6c2245e7.png)


# Inventory Package Actor
Util actor already containing some useful functions and the inventory component.

## Creating the Actor
This actor derives from AActor and the creation is the same as described by Unreal Engine: https://docs.unrealengine.com/4.26/en-US/ProgrammingAndScripting/ProgrammingWithCPP/UnrealArchitecture/Actors/

## Adding Items
To add items, you'll have some options:
* Using functions such as ```AddItems```  
* Manually adding via Editor  
![image](https://user-images.githubusercontent.com/77353979/232840228-20044d70-b4c0-4804-b974-376b9c49287e.png)

# Debugging
## Logging
* You can enable internal logs via: Project Settings -> Plugins -> Elementus Inventory -> Enable Internal Logs

## Status & Consumption
* Inventory Components also contains a function to assist debugging and monitor the consumption: ```DebugInventory```  
