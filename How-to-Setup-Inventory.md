## How to setup Inventory Manager.

Attach Inventory Manager to `GameState` used with `GameMode`.
### C++

#### Header
In the `protected` section (this is not necessary, however, I suggest placing the Variable in the `protected` section) add this line:
`UPROPERTY(EditDefaultsOnly, BlueprintReadOnly, Category="Inventory")`
`class UInventoryManagerComponent* InventoryManager = nullptr;`

#### C++
In C++ `Constructor` of your `GameState` class add those lines:
`InventoryManager = CreateDefaultSubobject<UInventoryManagerComponent>(TEXT("InventoryManagerComponent"));`

You will need to add header include in the top, where other includes are:
`#include "Components/InventoryManagerComponent.h"`

#### Blueprint
...

## How to setup Inventory Component.



## How to setup Inventory Widgets.


