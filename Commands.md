## /bookofsouls

* **Permission:** nbteditor.bookofsouls
* **Alias:** /bos

To use this command you must be holding a Book of Souls (with exception of '/bookofsouls get' and '/bookofsouls getempty').

<table>
  <tr><td>/bookofsouls get &lt;entity&gt;</td><td>Creates a Book of Souls (BoS) for a certain type of entity.</td></tr>
  <tr><td>/bookofsouls getempty</td><td>Creates an empty Book of Souls, right-click an entity to capture its soul.</td></tr>
  <tr><td>/bookofsouls info</td><td>Displays entity information (also inside the book).</td></tr>
  <tr><td>/bookofsouls var &lt;variable&gt; ...</td><td>Edits a variable. There are many different types of variables. Use tab completion to help with the syntax.</td></tr>
  <tr><td>/bookofsouls clearvar &lt;variable&gt;</td><td>Clears a variable.</td></tr>
  <tr><td>/bookofsouls attr add &lt;attribute&gt; &lt;base&gt;</td><td>Adds an attribute (for mobs).</td></tr>
  <tr><td>/bookofsouls attr del &lt;attribute&gt;</td><td>Removes an attribute (for mobs).</td></tr>
  <tr><td>/bookofsouls attr delall</td><td>Removes all attributes (for mobs).</td></tr>
  <tr><td>/bookofsouls tocommand</td><td>Converts the BoS to a '/summon' command. Must be looking at a Command Block.</td></tr>
  <tr><td>/bookofsouls toegg</td><td>Creates a spawn egg from a BoS. Only some living entities can be spawned from eggs. Normal entity variation still applies (e.g. a Zombie egg can occasionally spawn a Zombie Villager).</td></tr>
  <tr><td>/bookofsouls refresh</td><td>Refreshes book contents by updating the internal data (useful to update the book after a plugin update).</td></tr>
</table>

## /nbtitem

* **Permission:** nbteditor.nbtitem
* **Alias:** /nbti

Any item can be used with this command, you must be holding the item to be edited.

<table>
  <tr><td>/nbtitem info</td><td>Displays item information.</td></tr>
  <tr><td>/nbtitem var &lt;variable&gt; ...</td><td>Edits a variable. There are many different types of variables. Use tab completion to help with the syntax.</td></tr>
  <tr><td>/nbtitem clearvar &lt;variable&gt;</td><td>Clears a variable.</td></tr>
  <tr><td>/nbtitem mod add &lt;attribute&gt; &lt;operation&gt; &lt;amount&gt; [slot] [name ...]</td><td>Adds an attribute modifier.</td></tr>
  <tr><td>/nbtitem mod del &lt;index&gt;</td><td>Removes an attribute modifier.</td></tr>
  <tr><td>/nbtitem mod delall</td><td>Removes all attribute modifiers.</td></tr>
  <tr><td>/nbtitem tocommand</td><td>Converts the item to a '/give' command. Must be looking at a Command Block.</td></tr>
</table>

## /nbttile

To use this command you must be looking at a nearby tile, only special tiles can be edited.

* **Permission:** nbteditor.nbttile
* **Alias:** /nbtt

<table>
  <tr><td>/nbttile info</td><td>Displays tile information.</td></tr>
  <tr><td>/nbttile var &lt;variable&gt; ...</td><td>Edits a variable. There are many different types of variables. Use tab completion to help with the syntax.</td></tr>
  <tr><td>/nbttile clearvar &lt;variable&gt;</td><td>Clears a variable.</td></tr>
  <tr><td>/nbttile copy</td><td>Copies tile data.</td></tr>
  <tr><td>/nbttile paste</td><td>Pastes tile data.</td></tr>
  <tr><td>/nbttile tocommand</td><td>Converts the tile to a '/setblock' command by creating a Command Block below the tile.</td></tr>
</table>

## /nbtspawner

* **Permission:** nbteditor.nbtspawner
* **Alias:** /nbts

To use this command you must be looking at a nearby spawner.

**The /nbtspawner command has all the sub-commands of /nbttile plus a few more...**

<table>
  <tr><td>/nbtspawner add &lt;entity&gt; [weight]</td><td>Adds an entity as spawning possibility, weight sets the probability of spawning.</td></tr>
  <tr><td>/nbtspawner additem [weight]</td><td>Adds an entity from an item as spawning possibility, weight sets the probability of spawning. The item can be a Book of Souls, a Firework Rocket or a Spawn Egg.</td></tr>
  <tr><td>/nbtspawner del &lt;index&gt;</td><td>Removes an entity from the spawner, by index.</td></tr>
  <tr><td>/nbtspawner setpos &lt;x&gt; &lt;y&gt; &lt;z&gt; [index]</td><td>Sets the position of spawning for an entity, by index. If no index is provided it will set the position for all entities.</td></tr>
  <tr><td>/nbtspawner clear</td><td>Clears all entities (resets the spawner to a pig spawner, all variables will remain).</td></tr>
  <tr><td>/nbtspawner see</td><td>Opens an inventory showing all Books of Souls that represent all entities (limited to 54). You cannot edit a spawner with this command, this is useful for getting copies of the entities.</td></tr>
</table>

## /itemstorage

* **Permission:** nbteditor.itemstorage
* **Alias:** /is

Used to store and retrieve items, useful to store BoSs and other edited items.

<table>
  <tr><td>/itemstorage store &lt;name&gt;</td><td>Stores an item.</td></tr>
  <tr><td>/itemstorage get &lt;name&gt; [player]</td><td>Retrieves an item.</td></tr>
  <tr><td>/itemstorage info &lt;name&gt;</td><td>Displays information about an item.</td></tr>
  <tr><td>/itemstorage update &lt;name&gt;</td><td>Updates an item, the type and name must be the same.</td></tr>
  <tr><td>/itemstorage remove &lt;name&gt;</td><td>Removes an item from storage.</td></tr>
  <tr><td>/itemstorage list</td><td>Lists stored items.</td></tr>
</table>

## /nbtenchant

* **Permission:** nbteditor.nbtenchant
* **Alias:** /nbte

Used to enchant any item with any combination of enchantments. You must be holding the item to be enchanted.

<table>
  <tr><td>/nbtenchant &lt;enchantment&gt; [level]</td><td>Adds/Updates item enchantments. Use level = 0 to remove a specific enchantment.</td></tr>
  <tr><td>/nbtenchant clear</td><td>Clears all enchantments from the item.</td></tr>
</table>

If no level is provided it will cap at the normal max level for that enchantment.

When used on enchanted books it will save the enchantment on the book to be used on an anvil. It will not apply the enchantment to the book itself.

## /nbtpotion

* **Permission:** nbteditor.nbtpotion
* **Alias:** /nbtp

Used to edit custom potions, grab any potion and run the command.

* The original effect of the potion will be removed when adding a custom one.
* The potion will be called 'Uncraftable Potion' (use '/nbtitem var Name' to rename items).

<table>
  <tr><td>/nbtpotion &lt;effect&gt; [level] [duration]</td><td>Adds/Updates potion effects. Use level = 0 to remove a specific effect.</td></tr>
</table>

The level defaults to 1 and the time to 30 seconds (with exception of InstantDamage and InstantHealth).

Duration is in ticks (20 ticks = 1 sec.) or with the format 0000d00h00m00s, e.g. 1m30s for 1 minute and 30 seconds.
