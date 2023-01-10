* Important for it to work are `uHandSelection`, `sSelectedItemForm`, `uType`, `uSlotAction` 
* `uHandSelection` (0 = single, 1 = both) 
* `sSelectedItemForm` (mod.esp|form)
* `uType` (0 = weapon, 1 = magic, 2 = shield, 3 = shout, 4 = power, 5 = consumable, 6 = item/armor)
* `uSlotAction` (0 = equip, 1 = instant), Instant will only work for Magic/Spells and Powers (the equipped slots will stay as they are)
* `uSelectedItemLeft` same as `sSelectedItemForm` (Just set if the Weapon/Spell does not use both Slots)
* `uTypeLeft` same as `uType` (but it does not need to have the same type)

## Example for Bow, needs Both hands
```
[TopPage]
uHandSelection = 1
uSelectedItem = 0
sSelectedItemForm = Simple Smithing Overhaul.esp|93fbf
uSelectedItemLeft = 2
sSelectedItemFormLeft = 0
uType = 0
uSlotAction = 0
```

## Example for Magic, Instant Casting, 2 Spells
```
[RightPage]
uHandSelection = 0
uType = 1
sSelectedItemForm = Skyrim.esm|5ad5c
uTypeLeft = 1
uSelectedItemLeft = 1
sSelectedItemFormLeft = MysticismMagic.esp|c4dc3a
uSelectedItem = 0
uSlotAction = 1
uSlotActionLeft = 1
```

## Example Dual Wield
```
[BottomPage]
sSelectedItemForm = Simple Smithing Overhaul.esp|93fc6
uType = 0
uSelectedItem = 2
uHandSelection = 0
uSelectedItemLeft = 2
sSelectedItemFormLeft = Simple Smithing Overhaul.esp|93fc6
```

## Example Custom Crafted Potion, with a dynamic form
```
[LeftPage]
uType = 5
uSelectedItem = 3
sSelectedItemForm = dynamic|ff001942
uHandSelection = 1
uTypeLeft = 1
uSelectedItemLeft = 2
sSelectedItemFormLeft = 0
uSlotAction = 0
uSlotActionLeft = 0
```

