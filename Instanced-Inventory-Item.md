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