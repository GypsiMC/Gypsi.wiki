# Documentation
Documents all of the things in Gypsi.
## public class `SimpleItem()`
A simple item with no properties.
#### `.register(String modid, String itemname)`
Registers the item into Minecraft.
#### `.fromItem(Item itemIn) -> SimpleItem`
Returns the instance of SimpleItem, with a different regular Minecraft item attached.
#### `.result() -> Item`
Returns the item contained inside the instance.
## public class `AdvancedItem(Properties properties)`
An advanced item with custom properties.
## public class `SimpleBlock()`
A simple block with no properties.
#### `.register(String modid, String blockname)`
Registers the block into Minecraft.
#### `.fromBlock(Block blockIn) -> SimpleBlock`
Returns the instance of SimpleBlock, with a different regular Minecraft block attached.
#### `.result() -> Block`
Returns the block contained inside the instance.
## public class `AdvancedBlock()`
An advanced block with custom properties.
## public class `SimpleBlockItem(Block/SimpleBlock blockIn)`
A simple block item with no properties.
#### `.result() -> BlockItem`
Returns the BlockItem contained inside the instance.
#### `.fromBlockItem(BlockItem blockItemIn) -> SimpleBlockItem`
Returns the instance of SimpleBlockItem, with a different regular Minecraft BlockItem attached.
#### `.register(String modid, String blockItemName) -> SimpleBlockItem`
Registers the BlockItem into Minecraft.