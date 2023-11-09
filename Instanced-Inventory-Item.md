# UMounteaInstancedItem

Imagine you're playing a video game where you can collect and use various items, like potions, swords, or armor. In the game's code, there's a special blueprint for every item you can own, and that blueprint is what we call `UMounteaInstancedItem`. It's like a recipe that tells the game exactly what an item is and what it can do.

## What Does UMounteaInstancedItem Do?

This "recipe" is used to create items in your game's inventory. Every time you pick up an item in the game, `UMounteaInstancedItem` makes sure that the item is added correctly, with all the right details like:

- What kind of item it is (Is it a potion? A piece of armor?).
- How many of them you have (Do you have 3 potions or just 1?).
- Special characteristics (Is it a fire potion? Does it make you invisible?).
- Where it belongs in the game world (Which level or area is it found in?).

## Key Terms

- **Item**: An object that a player can collect or use in the game.
- **Inventory**: A collection of items that the player holds.
- **Replicate**: To make sure that what one player sees on their screen is exactly what another player sees on theirs when playing online.

## Main Features

### Starting Up

- **InitializeNewItem**: Think of this as the "create" button. It sets up a new item with all the details it needs to exist in the game.

### Changing Item Details

- **UpdateQuantity**: This changes how many of that item you have. If you use one potion, this will subtract one from your total.
- **AddItemFlag**: Flags are like labels that help define what the item can do. This feature lets you add a new label.
- **RemoveItemFlag**: If you need to take a label off, this is the feature you use.

### Keeping Things Fair and In Sync

- **SetOwningInventory**: This tells the game who owns the item. It's like writing your name on your game controller so everyone knows it's yours.
- **MarkDirtyForReplication**: This is like hitting the "refresh" button on a webpage. It makes sure everyone in the game knows about any changes made to an item.

### Special Actions

- **DestroyItem**: When an item is no longer needed or used, this will remove it from the game.

## When Things Change

There are special alarms (called "Events" in coding) that go off when something happens to an item:

- **OnItemBeginPlay**: When an item first appears in the game, this alarm goes off.
- **OnItemInitialized**: When the item is all set up and ready to go, this alarm lets the game know.
- **OnItemModified**: If anything about the item changes (like you use part of it, or it gets an upgrade), this alarm sounds.

---

This blueprint is like a behind-the-scenes manager for all the items in your game. It keeps track of everything you collect, use, or change, making sure that your game experience is smooth and fun!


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