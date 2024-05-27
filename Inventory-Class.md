# InventoryLib::Inventory

Any object that should carry an inventory needs this as a variable. The inventory holds all the items and these items and their location in the inventory can be accessed. Items can be added and removed, sorted and filtered for a visual representation of the inventory.

```c++
#include "Inventory.h"
```
<br><br>
## Typedefs
| Original | Typedef |
| -------- | ------- |
| std::shared_ptr\<BaseItem\> | SharedPtrBaseItem |
| std::vector\<SharedPtrBaseItem\> | BaseItemVector |
| std::unique_ptr\<BaseItemVector\> | UniquePtrBaseItemVector |

<br><br>
## Protected Members
| Type | Name | Default Value | Description |
| ---- | ---- | ------------- | ----------- |
| int | maxSlots | -1 | Limits the amount of item slots available. Anything below 1 disables the limit. Once hte limit is reached no more new items can be added |
| bool | autoResize | false | Whether or not the inventory should resize itself up to the maxSlots or not. It will always keep some slots available until the inventory is full. |
| float | maxCarryWeight | -1.0f | Values below 0 disables this feature. The amount of weight the item should be able to carry until the |
| float | weight | 0.0f | The weight of the inventory itself, useful to resemble bags, chests etc. that each weigh a different amount |
| UniquePtrBaseItemVector | items | - | This is the actual inventory where all items lie. This inventory gets sorted and accessed whenever new items get added or items get removed. |
| protected | bool | lastNameSortWasAscending | false | This variable is used to know if the current sort is the same as what we sorted before and if it was we can use the already sorted version instead of having to resort the inventory. We trade speed for memory.  |
| UniquePtrBaseItemVector | itemsSortedByName | - | Holds an already sorted version of the inventory. This can be applied when sorting again. |
| protected | bool | lastTagSortWasAscending | false | This variable is used to know if the current sort is the same as what we sorted before and if it was we can use the already sorted version instead of having to resort the inventory. We trade speed for memory. |
| UniquePtrBaseItemVector | itemsSortedByTag | - | Holds an already sorted version of the inventory. This can be applied when sorting again. |
| bool | lastStackSortWasAscending | false | This variable is used to know if the current sort is the same as what we sorted before and if it was we can use the already sorted version instead of having to resort the inventory. We trade speed for memory. |
| UniquePtrBaseItemVector | itemsSortedByStack | - | Holds an already sorted version of the inventory. This can be applied when sorting again. |

<br><br>

## Public Methods
| Type | Name | Parameter | Description |
| ---- | ---- | ------------- | ----------- |
| virtual bool | SetSlotCount | int newSlotCount | Changes the amount of items in the inventory. When Auto-Resize is enabled this won't work properly, also this can not change the value in the maxSlots variable. This is used when the player can unlock new slots, this way the inventory can both show the max amount of slots as well as the available slots. Best to not use Auto-Resize with this. Return whether resizing succeded or was not possible. |
| virtual bool | AddItem | BaseItem* item | Adds the item to wherever possible. It first tries to add it to an existing item stack of the same item and if that is not possible it will create a new item stack. Returns whether it added the item or not. |
| virtual bool | AddItemInSlot | BaseItem* item, <br>int slot | Tries to add the item to the given slot. If the slot already contains the same item it tries to increase it's stack. If the item stack that gets put in is too big for the slot it does not get added. Returns whether or not the item was added or not. |
| virtual bool | RemoveItem | BaseItem* item, <br>int amount = -1 | Tries to remove an equal item to that given as parameter. If amount is above -1 it tries to remove only a certain amount from the item stack. Returns whether or not it was possible to remove given item and amount. |
| virtual bool | RemoveItemInSlot | int slot, <br>int amount = -1 | Tries to remove the item in the slot given as parameter. If amount is above -1 it tries to remove only a certain amount from the item stack. Returns whether or not it was possible to remove item in that slot and amount. |
| virtual void | Sort | std::function\<bool\><br>(const SharedPtrBaseItem&, const SharedPtrBaseItem&) <br>comparison | Sorts the inventory with the given sorting function. Uses a bubble sort, so item two will be in the slot+1 of item one. This is useful if BaseItem gets inherited and used to have more ways of sorting that the user can make themselves. |
| virtual void | SortByName | bool ascending | Sorts the inventory using the sort function and checking the names. Ascending goes from a-z, descending from z->a. If the inventory was already sorted it will use the cached version. |
| virtual void | SortByTag | bool ascending | Sorts the inventory using the sort function and checking the tags. Ascending goes from a->z, descending from z->a. If the inventory was already sorted it will use the cached version. |
| virtual void | SortByStack | bool ascending | Sorts the inventory using the sort function and checking the current stack. Ascending goes from low->high, descending from high->low. If the inventory was already sorted it will use the cached version. |
| virtual std::vector<br>\<SharedPtrBaseItem\> | GetAllItems<br>ByComparison | std::function\<bool\><br>(const SharedPtrBaseItem& item) <br>comparison | Returns a vector with all items that meet the comparing function. |
| virtual std::vector<br>\<SharedPtrBaseItem\> | GetAllItems<br>WithTag | std::string tag | Uses the GetAllItemsByComparison function. Returns a vector with all items that have this exact tag. |
| virtual std::vector<br>\<SharedPtrBaseItem\> | GetAllItems<br>ThatContain | std::string part | Uses the GetAllItemsByComparison function. Returns a vector with all items that contain the part parameter in their name, tag or ID. |
| virtual void | MoveItemToSlot | int itemPos, <br>int newItemPos | Places the item from itemPos into the slot of newItemPos and the item from newitemPos to itemPos. |
| virtual void | ClearPresortedVectors | - | Helper function. Invalidates all presorted vectors. Gets automatically called when adding or removing items. |
| virtual <br>SharedPtrBaseItem const | GetItemInSlot | int slot | Returns the item in the given slot or null if the item does not exist or the given slot is out of range. |
| virtual float const | GetCurrent<br>CarryingWeight | - | Only useful when using weight. Returns the total weight of all items combined. |
| virtual std::string const | GetInventoryStructure | bool readable = true | Returns all items in the inventory as string. Good for validation that all items are showing. Can be used for serialization. |
| virtual std::string const | GetItemAsString | BaseItem item, <br>bool readable | Extended Call for [BaseItem.GetAsString](https://github.com/Nyntex/Inventory-Library/wiki/BaseItem-Class#-methods) |
| virtual std::vector<br>\<int\> const | FindItem | BaseItem* item, <br>bool allowFullStacks = true | Tries to find items that equal the given item, ignoring the current amount of items on that stack. Returns an empty vector when no matching item was found. |
| virtual bool const | HasItem | BaseItem* item, <br>int amount = 1 | Returns whether or not the inventory contains an equal item and at least the amount specified. First parameter can also be nullptr in order to know if their is an empty slot. |
| virtual <br>std::vector\<int\> const | GetSlotsWithItem | BaseItem* item | Returns a vector with all slots that contain items that are equal to the given item. Can also be used to received all empty slots when giving a nullptr as parameter. |
| virtual bool const | HasEnoughSpace<br>ToAddItem | BaseItem* item | Returns whether or not the inventory has space to add the given item. This takes the current stack of the parameter into consideration.  |
| virtual int const | GetInventorySize | - | Returns the size of the items member. |
| virtual bool const | IsInventoryFull | bool checkStacks = false | Returns if their is another empty slot if check stacks is false, otherwise it returns whether every stack is full or not. Also returns false if their is an empty slot. |
| virtual bool const | IsItemInSlotValid | int slot | Returns false when the parameter is out of range of the inventory and when the item is either a nullptr or a broken item, like having a currentStack of \<1 |
| virtual bool const | IsSlotValid | int slot | Returns whether or not the slot is in range or not. |

<br><br>
## Constructors
constructor with arguments
```c++
Inventory
(
    int newSlotCount = 1, 
    float newWeight = -1, 
    int maxSlots = -1, 
    bool newAutoResize = false, 
    float maxWeight = -1.0f
);
```
<br><br>
copy constructor
```c++
Inventory
(
    const Inventory& other
);
```

<br><br>
## Includes
```c++
#include <functional>
#include <memory>
#include "BaseItem.h"
#include <vector>
#include <string>
```




