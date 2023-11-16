# Flow
```mermaid
graph TD
    A[AddItemToInventory_Implementation] -->|Not Authority| B(AddItemToInventory_Server)
    A -->|Authority| C[Process Add Item Logic]
    C --> D{Item Added Successfully?}
    D -->|Yes| E[Broadcast OnItemAdded]
    E --> F[Broadcast OnInventoryUpdated]
    D -->|No| G[Handle Failure]

    H[RemoveItemFromInventory_Implementation] -->|Not Authority| I(RemoveItemFromInventory_Server)
    H -->|Authority| J[Process Remove Item Logic]
    J --> K{Item Removed Successfully?}
    K -->|Yes| L[Broadcast OnItemRemoved]
    L --> M[Broadcast OnInventoryUpdated]
    K -->|No| N[Handle Failure]

    O[ReduceItemInInventory_Implementation] -->|Not Authority| P(ReduceItemInInventory_Server)
    O -->|Authority| Q[Process Reduce Item Quantity Logic]
    Q --> R{Item Quantity Reduced Successfully?}
    R -->|Yes| S[Broadcast OnItemUpdated]
    S --> T[Broadcast OnInventoryUpdated]
    R -->|No| U[Handle Failure]

    B --> V[Server Processes Add Item]
    I --> W[Server Processes Remove Item]
    P --> X[Server Processes Reduce Item Quantity]
    V --> E
    W --> L
    X --> S

    Y[Client Functions] --> Z[PostItemAdded_Client]
    Y --> AA[PostItemRemoved_Client]
    Y --> AB[PostItemUpdated_Client]
```