# Flow
```mermaid
graph TD
    A[Start] -->|Function Call| B[AddItemToInventory_Implementation]
    B -->|Validate Request| C[Check Authority]
    C -->|No Authority| D[AddItemToInventory_Server]
    C -->|Has Authority| E[Execute Add Item Logic]
    E -->|Search for Existing Item| F[Existing Item Check]
    F -->|Exists| G[Update Existing Item]
    F -->|Doesn't Exist| H[Create New Item]
    G --> U[OnItemUpdated Event]
    H --> J[OnItemAdded Event]

    A -->|Function Call| K[RemoveItemFromInventory_Implementation]
    K -->|Validate Request| L[Check Authority]
    L -->|No Authority| M[RemoveItemFromInventory_Server]
    L -->|Has Authority| N[Execute Remove Item Logic]
    N --> O[OnItemRemoved Event]

    A -->|Function Call| P[ReduceItemInInventory_Implementation]
    P -->|Validate Request| Q[Check Authority]
    Q -->|No Authority| R[ReduceItemInInventory_Server]
    Q -->|Has Authority| S[Execute Reduce Item Logic]
    S -->|Check Remaining Quantity| T[Quantity > 0 or <= 0]
    T -->|> 0| U[OnItemUpdated Event]
    T -->|<= 0| K[Trigger Remove Item Logic]

    D -.->|Network Communication| E
    M -.->|Network Communication| N
    R -.->|Network Communication| S
```