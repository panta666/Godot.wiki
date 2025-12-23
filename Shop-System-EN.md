### Shop System

The shop system allows players to spend coins collected in both the Realworld and Dreamworld to purchase permanent upgrades for the Dreamworld Player.

---

### Shop Structure (`shop.gd`)

A shop is an in-world object that players can interact with. It is composed of:
- **`Interactable`**: An `Area2D` that detects the player and displays the interaction prompt ("to open the shop").
- **`ShopUI`**: A `CanvasLayer` that provides the graphical interface for browsing and buying items.

#### Shop Unlocking
Shops are not always available. They check with the `SaveManager` to see if they should be active:
```gdscript
interactable.is_interactable = SaveManager.is_shop_unlocked()
```

---

### Shop UI & Buying Logic (`shop_ui.gd`)

The `ShopUI` manages the display of items using `ShopData` resources.

#### Filtering Purchased Items
The shop automatically hides items that the player has already bought by checking the `player_stats` in the `SaveManager`:
```gdscript
func update_shop_items() -> void:
    shop.shop_items = shop.shop_items.filter(func(item: ShopData) -> bool:
        var key = item.powerup_name
        return not SaveManager.save_data["player_stats"].get(key, false)
    )
```

#### The Purchase Process
1. **Validation**: Checks if the player has enough "realworld" coins.
2. **Confirmation**: Displays a popup to prevent accidental purchases.
3. **Execution**:
    - Deducts coins via `GlobalScript.decrease_realworld_coins()`.
    - Updates `SaveManager.save_data["player_stats"]` with the new ability flag.
    - Saves the game state to disk.
    - Removes the item from the current shop view.

---

### Available Upgrades

Upgrades are stored in the `shop_items/` directory as resources. Standard upgrades include:
- **Dash**: Unlocks the high-speed dash ability.
- **Double Jump**: Allows for a second jump in mid-air.
- **Range Attack**: Unlocks the ability to fire projectiles (Fireballs).
- **Range Attack Increase**: Adds more charges to the projectile system.
- **Crouching**: Unlocks the ability to duck and move through small gaps.

---

### Economy Integration
While coins can be collected in individual levels (Dreamworld), they are aggregated into a central "realworld" coin count when a level is completed or a boss is defeated. This total is what the shop uses for transactions, bridging the progression between the two worlds.
