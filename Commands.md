> All the commands explained here.
> 
> **Looking for just the permissions?**
> [List of Permissions](https://github.com/TryHardDood/AdvancedKitsReloaded/wiki/Permissions)

## Index
- [kit &lt;command&gt;](#kit-command)
- [kit use &lt;kitname&gt; command](#kit-use-kitname-command)
- [kit buy &lt;kitname&gt; command](#kit-buy-kitname-command)
- [kit view &lt;kitname&gt; command](#kit-view-kitname-command)
- [kit create &lt;kitname&gt; command](#kit-create-kitname-command)
- [kit delete &lt;kitname&gt; command](#kit-delete-kitname-command)
- [kit edit &lt;kitname&gt; command](#kit-edit-kitname-command)
- [kit flag &lt;kitname&gt; &lt;flag&gt; &lt;value&gt; [world] command](#kit-flag-kitname-flag-value-world-command)
- [kit give &lt;kitname&gt; &lt;player&gt; [forceuse] command](#kit-give-kitname-player-forceuse-command)

## kit &lt;command&gt;

**Description:**

Opens up a GUI where you can take a look at the kits' items.

**Usage:**

`/kit [subcommands]`

**Aliases:**

`akit, advancedkits, kits, akits`

**Permission:**

`none`

[Back to top](#index)

## kit use &lt;kitname&gt; command

**Description:**

Without arguments it opens up a GUI where you can take a look at the kits you already have.

With arguments it will use the kit.

**Usage:**

`/kit use <kitname>`

**Aliases:**

`none`

**Permission:**

`advancedkits.use`

[Back to top](#index)

## kit buy &lt;kitname&gt; command

**Description:**

Without arguments it opens up a GUI where you can take a look at the kits you don't have.

With arguments it will buy the kit.

**Usage:**

`/kit buy <kitname>`

**Aliases:**

`none`

**Permission:**

`advancedkits.buy`

[Back to top](#index)

## kit view &lt;kitname&gt; command

**Description:**

Without arguments it opens up a GUI where you can take a look at the kits.

With arguments it will open up a GUI with the kit's items.

**Usage:**

`/kit view <kitname>`

**Aliases:**

`none`

**Permission:**

`advancedkits.view`

[Back to top](#index)

## kit create &lt;kitname&gt; command

**Description:**

It opens up a GUI where you can add the items to the kit.

**Usage:**

`/kit create <kitname>`

**Aliases:**

`none`

**Permission:**

`advancedkits.create`

[Back to top](#index)

## kit delete &lt;kitname&gt; command

**Description:**

Without arguments it opens up a GUI where you can choose the kit.

With arguments it will open up a GUI to confirm deletion.

**Usage:**

`/kit delete <kitname>`

**Aliases:**

`none`

**Permission:**

`advancedkits.delete`

[Back to top](#index)

## kit edit &lt;kitname&gt; command

**Description:**

Without arguments it opens up a GUI where you can choose the kit.

With arguments it will open up a GUI where you can edit the kit items.

**Usage:**

`/kit edit <kitname>`

**Aliases:**

`none`

**Permission:**

`advancedkits.edit`

[Back to top](#index)

## kit flag &lt;kitname&gt; &lt;flag&gt; &lt;value&gt; [world] command

**Description:**

It will set a flag to the desired value.

*See the [Flags](https://github.com/TryHardDood/AdvancedKitsReloaded/wiki/Flags) wiki page.*

**Usage:**

`/kit flag <kitname> <flag> <value> [world]`

**Aliases:**

`none`

**Permission:**

`advancedkits.flag`

[Back to top](#index)

## kit give &lt;kitname&gt; &lt;player&gt; [forceuse] command

**Description:**

It will give a kit to a player.

- `forceuse` = Makes the player automatically get the kit items without checking anything.
- `unlock`= Should it unlock the kit for the player.

**Usage:**

`/kit give <kitname> <player> [forceuse] [unlock]`

**Aliases:**

`none`

**Permission:**

`advancedkits.give`

**Examples:**
- `/kit give MyKit TryHardDood true false` - The player will recieve the items but he can't use the kit because he didn't unlock it.
- `/kit give MyKit TryHardDood false false` - The player will not recieve the items but he can use the kit because the kit was unlocked for him.

[Back to top](#index)