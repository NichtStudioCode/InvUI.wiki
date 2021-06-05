This page explains the basics of InvUI - how to create a GUI and how to add Items to it.

# GUIs and Windows
To display an inventory to a player you need two things: a GUI and a Window.

The GUI contains all UI Elements (Items), while a Window is the thing that actually displays it to a user and is directly tied to a bukkit inventory.

This approach allows for a very flexible usage of GUIs by not tying them to a specific Inventory type (like Chest, Dropper, Hopper, Anvil or the Player Inventory). This also allows for nested GUIs, which can be very helpful when you're trying to create a more complex menu.

There are two different ways to create a GUI. You can either directly create a new instance or use the GUI Builder.

## Creating a GUI with the GUIBuilder
This is a little example of how you would go about creating a GUI using the GUIBuilder:
```java
GUI gui = new GUIBuilder(GUIType.NORMAL, 9, 4)
    .setStructure("" +
        "# # # # # # # # #" +
        "# . . . . . . . #" +
        "# . . . . . . . #" +
        "# # # # # # # # #")
    .addIngredient('#', new SimpleItem(new ItemBuilder(Material.BLACK_STAINED_GLASS_PANE)))
    .build();
```
When displayed with Window a using `new SimpleWindow(player, "InvUI", gui).show();`, the inventory looks like this:

![](https://i.imgur.com/MZmFbnJ.png)

## Creating a GUI without the GUI Builder
If you don't want to use the GUI Builder you can also create a GUI manually.
The normal GUI type is called `SimpleGUI` and this is how you would use it:
```java
// create the GUI
GUI gui = new SimpleGUI(9, 4);

// set items using x and y coordinates
gui.setItem(0, 0, item);

// set an item using the slot index
gui.setItem(10, item);

// use a Structure to add items (like in the GUI Builder)
Structure structure = new Structure("" +
        "# # # # # # # # #" +
        "# . . . . . . . #" +
        "# . . . . . . . #" +
        "# # # # # # # # #")
    .addIngredient('#', item);

gui.applyStructure(structure);
```

## Items in GUIs
So now that you know how to create GUIs, you'll need to add UI Elements (`Items`) to them.
I have already shown one type of `Item`, the `SimpleItem`.

The `SimpleItem` is a static `Item`. It can not change its appearance and does not do anything when clicked. This makes it perfect for placeholders like glass panes, which don't do anything.

To create your own Item, you will need to inherit from either `BaseItem` (if you want to be able to change its appearance) or `SimpleItem` (if you don't need to change its appearance)

In this example, I inherited from `BaseItem`.
Every time a player clicks on the `Item`, a counter will be incremented and the number on the Item will change.
```java
public class CountItem extends BaseItem {
    
    private int count;
    
    @Override
    public ItemBuilder getItemBuilder() {
        return new ItemBuilder(Material.DIAMOND).setDisplayName("Count: " + count);
    }
    
    @Override
    public void handleClick(ClickType clickType, Player player, InventoryClickEvent event) {
        if (clickType.isLeftClick()) {
            count++; // increment if left click
        } else {
            count--; // else decrement
        }
        
        notifyWindows(); // this will update the ItemStack that is displayed to the player
    }
    
}
```
The `notifyWindows` call is very important. It will tell all Windows that are currently displaying that Item to redraw it. They will call the `getItemBuilder` method and display the new ItemStack to the Player.

After adding the Item to the GUI as described above, it will look like this:

![](https://i.imgur.com/bTEFRqc.gif)

