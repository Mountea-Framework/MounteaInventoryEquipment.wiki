# Pickup and Loot

The Pickup and Loot system allows players to pick up and loot items from various sources, like treasure chests or defeated enemies. This system is part of a larger inventory management system that handles storing and managing items that players encounter during the game.

## Key Components

### Interfaces and Components

1. **Interface (`IMounteaLootingInterface`)**: 
   - This is like a contract that defines what actions can be done with the loot, such as picking up an item or looting everything available.
   - It has functions to set or get the source (where the loot comes from) and the target (where the loot goes).

2. **Lootable Component (`UMounteaLootableComponent`)**: 
   - This is attached to objects in the game that can be looted. 
   - It uses the rules set by the interface to control how items are picked up or looted.

### Functions and Their Roles

1. **Getting and Setting Inventories**: 
   - Functions like `GetSourceInventory` and `SetSourceInventory` deal with identifying where the loot comes from.
   - Similarly, `GetTargetInventory` and `SetTargetInventory` identify where the looted items will go (usually the player's inventory).

2. **Looting Items**: 
   - The function `LootItem` allows the player to loot specific items.
   - `LootAllItems` lets the player loot all available items from the source.

3. **Utility Functions**:
   - `GetOwningActor` identifies the game object to which the lootable component is attached.
   - `DoesHaveAuthority` checks if the player has the authority to loot, ensuring that only the player who is allowed to loot can do so.

4. **Server Functions**:
   - Functions like `SetSourceInventory_Server` and `LootItem_Server` are used in networked or multiplayer games. They ensure that looting actions are properly communicated across the network to all players.

5. **Editor Functionality**:
   - The `PostEditChangeProperty` function is used during the game's development, allowing game developers to make changes and see them reflected immediately in the game editor.

### Replication in Multiplayer Games

- In a multiplayer setting, it's important that when one player loots an item, all other players see that change. This is handled by the replication system, which synchronizes the game state across different players' computers or consoles.

### Setting Up the Source Component

- The function `SetupSourceComponent` is used to set up the inventory component that acts as the source of lootable items. It connects the lootable objects in the game world to the underlying inventory system.

## How It Works in the Game

- When a player approaches a lootable object (like a treasure chest), the game uses these components and interfaces to determine what items are available for looting.
- The player can then decide to loot specific items or everything available, and the system updates both the player's inventory and the loot source accordingly.
- In multiplayer games, this system ensures that all players see the same changes in real-time.

## Summary

In summary, the Pickup and Loot system is a key part of the game's inventory management. It allows players to interact with the game world, picking up and looting items, and enriches the gameplay experience, especially in multiplayer settings.
