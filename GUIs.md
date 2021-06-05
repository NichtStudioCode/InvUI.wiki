# What is a GUI in InvUI?
A GUI is basically a container for width * height SlotElements.
Each SlotElement can either be an Item, a reference to another GUI or a reference to a VirtualInventory.

Items and other SlotElements can be added using `gui.setItem(x, y, item);`, `gui.setItem(index, item);` or by using a Structure and applying that to the GUI `gui.applyStructure(structure);`.

GUIs cannot display anything to a player, a Window is used for that.

# Different types of GUIs
There are different GUI types available:
* Normal
* Paged
* Tab
* Scroll

## Normal GUI
Just a normal GUI without any special functionality. This example shows how to create one using the GUIBuilder:

```java
Item border = new SimpleItem(new ItemBuilder(Material.BLACK_STAINED_GLASS_PANE))
GUI gui = new GUIBuilder(GUIType.NORMAL, 9, 4)
    .setStructure("" +
        "# # # # # # # # #" +
        "# . . . . . . . #" +
        "# . . . . . . . #" +
        "# # # # # # # # #")
    .addIngredient('#', border)
    .build();
```
![](https://i.imgur.com/MZmFbnJ.png)

## Paged GUI
A paged GUI is an instance of Controllable. This means that it can contain one or multiple ControlItems, which would be the page forward and backwards buttons in this case.

First, we'll need to create an Item for going a page back:
```java
public class BackItem extends PageItem {
    
    public BackItem() {
        super(false, pagedGUI -> {
            ItemBuilder builder = new ItemBuilder(Material.RED_STAINED_GLASS_PANE);
            builder.setDisplayName("§7Previous page")
                .addLoreLines(pagedGUI.hasPageBefore()
                    ? "§7Go to page §e" + pagedGUI.getCurrentPageIndex() + "§7/§e" + pagedGUI.getPageAmount()
                    : "§cYou can't go further back");
            
            return builder;
        });
    }
    
}

```
This is an example for an Item that goes a page forward:
```java
public class ForwardItem extends PageItem {
    
    public ForwardItem() {
        super(true, pagedGUI -> {
            ItemBuilder builder = new ItemBuilder(Material.GREEN_STAINED_GLASS_PANE);
            builder.setDisplayName("§7Next page")
                .addLoreLines(pagedGUI.hasNextPage()
                    ? "§7Go to page §e" + (pagedGUI.getCurrentPageIndex() + 2) + "§7/§e" + pagedGUI.getPageAmount()
                    : "§cThere are no more pages");
            
            return builder;
        });
    }
    
}
```
_(More information about ControlItems in the Items section)_

Now that we've created the ControlItems, lets make the actual GUI:
```java
Item border = new SimpleItem(new ItemBuilder(Material.BLACK_STAINED_GLASS_PANE).setDisplayName("§r"));

// an example list of items to display
List<Item> items = Arrays.stream(Material.values())
    .filter(material -> !material.isAir() && material.isItem())
    .map(material -> new SimpleItem(new ItemBuilder(material)))
    .collect(Collectors.toList());

// create the gui
GUI gui = new GUIBuilder(GUIType.PAGED_ITEMS, 9, 4)
    .setStructure("" +
        "# # # # # # # # #" +
        "# x x x x x x x #" +
        "# x x x x x x x #" +
        "# # # < # > # # #")
    .addIngredient('x', Marker.ITEM_LIST_SLOT) // where paged items should be put
    .addIngredient('#', border)
    .addIngredient('<', new BackItem())
    .addIngredient('>', new ForwardItem())
    .setItems(items)
    .build();

// show the window
new SimpleWindow(player, "InvUI", gui).show();
```
In-game, it will look like this:

![](https://i.imgur.com/hyGz4V6.gif)

Instead of using Items, you can also use whole GUIs as pages. In the following example I used two slightly different versions of the GUI created above and added them as pages. Now I can switch between two paged GUIs.

```java
GUI gui = new GUIBuilder(GUIType.PAGED_GUIs, 9, 5)
    .setStructure("" +
        "x x x x x x x x x" +
        "x x x x x x x x x" +
        "x x x x x x x x x" +
        "x x x x x x x x x" +
        ". . < . . . > . .")
    .addIngredient('x', Marker.ITEM_LIST_SLOT) // where paged items should be put (in this case: the parts of the nested GUI)
    .addIngredient('<', new BackItem())
    .addIngredient('>', new ForwardItem())
    .setGUIs(Arrays.asList(page1GUI, page2GUI))
    .build();

// show the window
new SimpleWindow(player, "InvUI", gui).show();
```
In-game it looks like this:

![](https://i.imgur.com/ZySN7cW.gif)

## Tab GUI

## Scroll GUI
