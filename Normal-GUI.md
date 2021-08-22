Just a normal GUI without any special functionality. This example shows how to create one using the GUIBuilder:

```java
Item border = new SimpleItem(new ItemBuilder(Material.BLACK_STAINED_GLASS_PANE))
GUI gui = new GUIBuilder<>(GUIType.NORMAL, 9, 4)
    .setStructure("" +
        "# # # # # # # # #" +
        "# . . . . . . . #" +
        "# . . . . . . . #" +
        "# # # # # # # # #")
    .addIngredient('#', border)
    .build();
```
![](https://i.imgur.com/MZmFbnJ.png)