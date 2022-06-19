## Creating item

This setup if you use 1 file for all menus (same work also if you set up 1 menu for every file). 
```yaml
Menus:
  ######################################################
  # menu name. 
  Main_Menu:
    # menu key for all items in the menu (don´t change this name).
    Menu_Items:
      # one menu item.
      Menu_Icon:
        Glow: true
        Slot: 11
        Icon: SUNFLOWER
```
Or use this setup if you only have 1 menu (for example if you have 1 menu for every file).
```yaml
Menus:
 # menu key for all items in the menu (don´t change this name).
 Menu_Items:
   # one menu item.
   Menu_Icon:
   Glow: true
   Slot: 11
   Icon: SUNFLOWER
```
You also have this option.
```yaml
Menus:
# menu key for all items in the menu (don´t change this name).
Menu_Items:
  # one menu item.
  Menu_Icon:
  Glow: true
  Slot: 11
  Icon: SUNFLOWER
```
## Set material on item.

```yaml 
# the item type you can also use placeholders like %player_item_in_hand%.
# also options to use heads. Also can you return
# Item player has in hand or in armorslots.
# you can also use this in the beginning. to get different heads.
# uuid= - players universally unique identifier insisted of player name.
# base64= - is string like this eyJ0ZXh0dXJlcyI6eyJTS0lOIjp7InVybCI6Imh0dHA6Ly90ZXh0dXJlcy5taW5lY3JhZnQubmV0L3RleHR1cmUvOTkxNTI5MDVjNmUyOWVhYTkzOTY1YjVkMDY1YjFlMGVmNTI3NWE4YzY5YzcwNmZlZDZlMWU1NGVhMjllOWRmIn19fQ==
# url= - look like something like this https://textures.minecraft.net/texture/99152905c6e29eaa93965b5d065b1e0ef5275a8c69c706fed6e1e54ea29e9df
# Player_Skull - use the player name to get the head of player, use this placeholder %player_name% for example.
# As example how you use it: 
# Icon: Player_Skull=%player_name%
Icon: STONE
# You have this options too and don´t need add a Icon at all.  
# If you want item from players main_hand or off-hand shall be displayed on this slot 
# instead of the normal icon.
Item_from_hand: main_hand
# If you want a armorpiece shall show in this slot.
# You can use armor_helmet,armor_chestplate,armor_leggings,armor_boots.
Item_from_armor_slot: armor_helmet 
```
## amount

```yaml 
amount: 1 

```





