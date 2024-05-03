Creating interactive player interfaces based on various inventories is a common practice nowadays. There are plenty of libraries and full-fledged plugins dedicated to this. Jyraf is developed to cover most aspects, and creating such interfaces is no exception. All we need to do is use the `dev.ckateptb.minecraft.jyraf.menu.Menu#builder`. 

You'll be presented with a choice between chest and anvil. For anvil, we use [AnvilGUI](https://github.com/WesJD/AnvilGUI), so familiarize yourself with its documentation. As for chest, you'll be prompted for a title and number of rows. After that, you can choose whether the player can close the menu or edit it. But the most interesting part for us lies in the `updateContext`. Let's take a look at an example.
```java
        Menu.builder().chest(Text.of("Title"), 6)
                .addCloseHandler(event -> {
                    player.sendMessage("You closed the menu.");
                })
                .editable(false) // Is the player allowed to edit the menu?
                .closable(true) // Is the player allowed to close the menu?
                .updateContext(context -> { // Context is the entry point for rendering our interface
                    // We can create a non-clickable frame.
                    ItemFrame notClickable = context.item(Material.PAPER, itemBuilder -> {
                        itemBuilder.name("Not clickable frame");
                    });
                    // We can also create a clickable frame.
                    ButtonFrame clickableFrame = context.item(Material.PAPER, itemBuilder -> {
                        itemBuilder.name("Clickable frame");
                    }, event -> {
                        player.sendMessage("You clicked a frame.");
                    });
                    // After which, we can place these frames in the desired positions.
                    context.set(0, notClickable);
                    context.set(8, clickableFrame);
```
In general, this is already enough to build a good interface. But we didn't stop there and added a few more features.
```java
                    // We can create a pagination frame, which represents a collection of frames and an offset.
                    PageableFrame pagination = context.pagination(builder -> builder
                            .addFrames(/*...frames*/)
                            .build());
                    // We fill the entire specified row with our pagination.
                    context.row(2, pagination);
```
Now, when we call `pagination#addOffset`, we can simulate scrolling/page switching.

But that's not all. We have a frame with a condition, let's look at it.
```java
                    ConditionalFrame previous = context.conditional(
                            pagination::hasPrevious,
                            context.item(Material.ARROW, itemBuilder -> itemBuilder.name("previous"), event -> {
                                pagination.addOffset(-9);
                            }),
                            context.item(new ItemStack(Material.AIR))
                    );
                    ConditionalFrame next = context.conditional(
                            pagination::hasNext,
                            context.item(Material.ARROW, itemBuilder -> itemBuilder.name("next"), event -> {
                                pagination.addOffset(9);
                            }),
                            context.item(new ItemStack(Material.AIR))
                    );
                    context.set(18, previous);
                    context.set(26, next);
```
We created 2 frames with conditions that, if the condition is met, will display buttons to navigate to the next/previous page. If the condition is not met, they will remain empty. As a final step, we'll display the menu to the player.
```java
                })
                .build()
                .open(player);
```
It's important to know that if you modify frames in the menu after the menu has been assembled by the builder, you need to call `menu#invalidate`.