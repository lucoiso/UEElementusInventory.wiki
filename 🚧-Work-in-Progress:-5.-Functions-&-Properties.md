# Inventory Component
## Properties
* bAllowEmptySlots
* ElementusItems
* CurrentWeight
* MaxWeight
* MaxNumItems

## Functions
* GetCurrentWeight
* GetMaxWeight
* GetCurrentNumItems
* GetMaxNumItems
* GetItemsArray
* GetItemReferenceAt
* GetItemCopyAt
* CanReceiveItem
* CanGiveItem
* FindFirstItemIndexWithInfo
* FindFirstItemIndexWithTags
* FindAllItemIndexesWithInfo
* FindAllItemIndexesWithTags
* FindAllItemIndexesWithId
* ContainsItem
* IsInventoryEmpty
* DebugInventory
* ClearInventory
* UpdateWeight
* GetItemIndexesFrom
* GiveItemIndexesTo
* GetItemsFrom
* GiveItemsTo
* DiscardItemIndexes
* DiscardItems
* AddItems
* NotifyInventoryChange

## Delegates
* OnInventoryUpdate
* OnInventoryEmpty

# Inventory Package
## Properties
* PackageInventory
* bDestroyWhenInventoryIsEmpty

## Functions
* PutItemIntoPackage
* GetItemFromPackage
* SetDestroyOnEmpty
* GetDestroyOnEmpty
* BeginPackageDestruction

# Helper Functions
## Functions
* UnloadAllElementusItems
* UnloadElementusItem
* CompareItemInfo
* CompareItemData
* GetSingleItemDataById
* GetItemDataArrayById
* SearchElementusItemData
* GetAllElementusItemIds
* TradeElementusItem
* IsItemValid
* IsItemStackable
* GetItemTagsWithParentTag
* ElementusItemEnumTypeToString
* GetItemMetadatas
* GetItemRelations