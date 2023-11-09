# UMounteaInstancedItem Documentation

`UMounteaInstancedItem` is a class that represents an instance of an item in the Mountea inventory system. It handles the initialization, replication, and state management of inventory items.

## Constructor and Destructor

- `UMounteaInstancedItem()`: Constructor that initializes the replication key (`RepKey`) for the item.
- `~UMounteaInstancedItem()`: Destructor that traces the end of the object's lifetime.

## Initialization

- `InitializeNewItem_Implementation(const FItemInitParams& InitParams)`: Initializes a new item with the specified parameters. Returns `true` if successful.

## Data Setting

- `SetValidData()`: Validates and constructs item data.
- `SetSourceItem(UMounteaInventoryItemBase* NewSourceItem)`: Sets the item's source as another item base.
- `SetSourceTable(UMounteaInventoryItemsTable* Table, const FString& RowName)`: Sets the item's source as a data table.

## Item Construction

- `ConstructItem()`: Constructs the item data from either the base item or the data table, depending on the source.
- `CopyFromBaseItem()`: Copies configuration data from the base item.
- `CopyFromDataTable()`: Copies data from the source data table.

## Data Cleanup

- `CleanupData()`: Clears item data in preparation for destruction or re-initialization.

## Item Modification

- `UpdateQuantity(const int32& NewValue)`: Updates the item's quantity and marks it for replication.
- `DestroyItem()`: Prepares the item for destruction and marks it for replication.
- `AddItemFlag(const FGameplayTag& NewFlag)`: Adds a new flag to the item and marks it for replication.
- `SetItemFlags(const FGameplayTagContainer& NewFlags)`: Sets new flags for the item and marks it for replication.
- `RemoveItemFlag(const FGameplayTag& RemoveFlag)`: Removes a flag from the item and marks it for replication.

## Flag Queries

- `IsFlagSet(const FGameplayTag& QueryFlag) const`: Returns whether a specific flag is set.
- `AreFlagsSet(const FGameplayTagContainer& QueryFlags, const bool bSimpleSearch) const`: Checks if specific flags are set, with the option for simple or comprehensive search.

## Ownership and World Setting

- `SetOwningInventory(TScriptInterface<IMounteaInventoryInterface>& NewOwningInventory)`: Sets the owning inventory and marks the item for replication.
- `SetWorldFromLevel(ULevel* FromLevel)`: Sets the world based on a level reference.
- `SetWorld(UWorld* NewWorld)`: Sets the world reference for the item and marks it for replication.

## Authority

- `OwnerHasAuthority() const`: Checks if the owner has authority over the item.

## Replication

- `MarkDirtyForReplication()`: Increments the replication key and requests a network refresh.
- `GetLifetimeReplicatedProps(TArray<FLifetimeProperty>& OutLifetimeProps) const`: Sets up the properties that should be replicated across the network.

## Event Handlers

- `OnRep_Item()`: Handler called when the item is replicated.
- `OnRep_Quantity()`: Handler called when the item's quantity is replicated.

## Events

- `OnItemBeginPlay`: Broadcasts when the item has begun play.
- `OnItemInitialized`: Broadcasts when the item is initialized.
- `OnItemModified`: Broadcasts when the item is modified.

## Flow
```mermaid
flowchart TD;
    InitializeNewItem --> |True| SetWorld
    InitializeNewItem --> |True| SetSourceItemOrTable
    InitializeNewItem --> |False| End[End Function]

    SetWorld --> SetValidData
    SetSourceItemOrTable --> |SourceItem| SetSourceItem
    SetSourceItemOrTable --> |SourceTable| SetSourceTable
    SetSourceItemOrTable --> |None| End
    SetSourceItem --> SetValidData
    SetSourceTable --> SetValidData

    SetValidData --> |True| OnItemBeginPlay
    SetValidData --> |True| OnItemInitialized
    SetValidData --> |True| TraceLifetimeBegin
    SetValidData --> |False| LogError
    SetValidData --> |False| DestroyItem

    OnItemBeginPlay --> TraceLifetimeBegin
    OnItemInitialized --> TraceLifetimeBegin
    LogError --> DestroyItem

    UpdateQuantity --> MarkDirtyForReplication
    AddItemFlag --> MarkDirtyForReplication
    SetItemFlags --> MarkDirtyForReplication
    RemoveItemFlag --> MarkDirtyForReplication
    SetOwningInventory --> MarkDirtyForReplication
    SetWorldFromLevel --> SetWorld
    SetWorld --> MarkDirtyForReplication

    MarkDirtyForReplication --> Replicate
    Replicate --> |Network| OnRep_Item
    Replicate --> |Network| OnRep_Quantity
```