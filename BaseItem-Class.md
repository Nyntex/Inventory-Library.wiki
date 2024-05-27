## InventoryLib::BaseItem
This is the item that gets added to the inventory. You can choose to use it or inherit from to create your own items or, if you can't use the BaseItem nor inherit from it you can use your own items and create BaseItems based off of your items and compare these created items to your items to know where which item lies.

```c++
#include "BaseItem.h"
```
<br><br>
## [ ](#BaseItem-Members)Public Members
| Type | Definition | Default Value | Description |
| ---- | ---------- | ------------- | ----------- |
| std::string | name | "None" | Can be used to identify items or to show in-game. Can be changed. Items with different Names but same IDs can't be stacked |
| const std::string | ID | "000000-000000-000000" | Identification string that gets set on construction. This is to identify items, if one item has the same id as another they should be the same item. |
| const std::string | tag | "None" | The item tag or type. Used if inventories should only be able to carry specific item types. Gets set on construction and cannot be changed.|
| const int | stackSize | 64 | Limits the amount of items each item stack can handle. Gets set on construction and cannot be changed. Don't set below 1! |
| int | currentStack | 1 | The amount of items currently in the stack of items. If stackSize is reached no more items can be added. This limit is not enforced and can get ignored when setting the stack size directly. The string will either |
| float | weightPerItem | 0.0f | If you require item weight this is the way to set it. This value is the weight a single item weighs and does **not** give the weight of the whole item stack |
 
<br><br>
## [ ](#BaseItem-Methods)Public Methods
| Type | Definition | Parameter | Description |
| ---- | ---------- | --------- | ----------- | 
| bool const | IsValid | - | returns whether or not the item has valid data like the current stack is above 0 and that it's pointer is not null|
| virtual bool const | IsStackFull | - | returns whether or not the currentStack equals exactly the max stack size. If you decided to go over the limit it's your own fault. |
| virtual float const | WeightOfStack | - | returns the currentStack * [weightPerItem](https://github.com/Nyntex/Inventory-Library/wiki/BaseItem-Class#BaseItem-Members). |
| virtual std::string const | GetAsString | bool readable | returns this items information formatted in a string. Good for serialization. Either you get it as one straight line or seperated with the new line operator. |

<br><br>
## Constructors
Default Constructor
```c++
BaseItem(); 
```
<br><br>
Copy Constructor
```c++
BaseItem
(
    const BaseItem& other
);
```
<br><br>
Constructor with arguments
```c++
BaseItem
(
    std::string newName, 
    std::string newTag,
    std::string newID, 
    int newStackSize = 50, 
    int newCurrentStack = 1, 
    float newWeightPerItem = 0.f
);
```

<br><br>
## Available Operators

```c++
virtual bool operator== (const BaseItem& rhs);
virtual bool operator!= (const BaseItem& rhs);
virtual bool operator< (const BaseItem& rhs);
virtual bool operator> (const BaseItem& rhs);
virtual bool operator<= (const BaseItem& rhs);
virtual bool operator>= (const BaseItem& rhs);
```
<br><br>
## Includes
```c++
#include <string>
```