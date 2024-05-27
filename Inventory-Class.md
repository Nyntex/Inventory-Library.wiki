# InventoryLib::Inventory

Any object that should carry an inventory needs this as a variable. The inventory holds all the items and these items and their location in the inventory can be accessed. Items can be added and removed, sorted and filtered for a visual representation of the inventory.

```c++
#include "Inventory.h"
```

## Typedefs
| Original | Typedef |
| -------- | ------- |
| std::shared_ptr\<BaseItem\> | [ ](#Inventory-SharedPtrBaseItem)SharedPtrBaseItem |
| std::vector\<SharedPtrBaseItem\> | [ ](#Inventory-BaseItemVector)BaseItemVector |
| std::unique_ptr\<BaseItemVector\> | [ ](#Inventory-UniquePtrBaseItemVector)UniquePtrBaseItemVector |


## Members
| Accessability | Type | Name | Default Value | Description |
| ---------- | ---- | ---- | ------------- | ----------- |
| private | int | maxSlots | -1 | Limits the amount of item slots available. Anything below 1 disables the limit. Once hte limit is reached no more new items can be added |
| private | bool | autoResize | false | Whether or not the inventory should resize itself up to the maxSlots or not. It will always keep some slots available until the inventory is full. |
| private | float | maxCarryWeight | -1.0f | Values below 0 disables this feature. The amount of weight the item should be able to carry until the |
| private | float | weight | 0.0f | The weight of the inventory itself, useful to resemble bags, chests etc. that each weigh a different amount |
| private | [ ](https://github.com/Nyntex/Inventory-Library/wiki/Inventory-Class#Inventory-UniquePtrBaseItemVector)UniquePtrBaseItemVector | items | - | This is the actual inventory where all items lie. This inventory gets sorted and accessed whenever new items get added or items get removed. |
| private | bool | lastNameSortWasAscending | false | This variable is used to know if the current sort is the same as what we sorted before and if it was we can use the already sorted version instead of having to resort the inventory. We trade speed for memory.  |
| private | [UniquePtrBaseItemVector](https://github.com/Nyntex/Inventory-Library/wiki/Inventory-Class#Inventory-UniquePtrBaseItemVector)UniquePtrBaseItemVector | itemsSortedByName | - | Description |
| private | bool | lastTagSortWasAscending | false | This variable is used to know if the current sort is the same as what we sorted before and if it was we can use the already sorted version instead of having to resort the inventory. We trade speed for memory. |
| private | [UniquePtrBaseItemVector](https://github.com/Nyntex/Inventory-Library/wiki/Inventory-Class#Inventory-UniquePtrBaseItemVector)UniquePtrBaseItemVector | itemsSortedByTag | - | Description |
| private | bool | lastStackSortWasAscending | false | This variable is used to know if the current sort is the same as what we sorted before and if it was we can use the already sorted version instead of having to resort the inventory. We trade speed for memory. |
| private | [UniquePtrBaseItemVector](https://github.com/Nyntex/Inventory-Library/wiki/Inventory-Class#Inventory-UniquePtrBaseItemVector) | itemsSortedByStack | - | Description |

## Methods










