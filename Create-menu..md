## Setup for ether have all menus in single file or one menu in every file.
```yaml
Menus:
  # Menu name, need to be unique.
  Main_Menu:
    # menu size
    Menu_Size: 36
    # menu title
    Menu_Title: "&1Main menu"
    # slots you want to use to add fill items inside (used intern in the plugin).
    FillSpace: 9-35
    # max amount of item on the page (if you not fill all slots and wants more pages).
    Max_Amount_Of_Items: 13
    # if it shall update buttons when menu open (my menu API have this suport).
    Update_Buttons: true
    # Time when shall update the buttons.
    Global_Buttons_Delay: 5
    # menu key for all items in the menu (don´t change this name).
    Menu_Items:
      # button/item name, need to be unique.
      menu_button_1: 
        # the item type you can also use placeholders.
        Icon: STONE
        # If you want item from players main_hand or off-hand shall be displayed on this slot 
        # instead of the normal icon.
        Item_from_hand: main_hand
        # If you want a armorpiece shall show in this slot.
        # You can use armor_helmet,armor_chestplate,armor_leggings,armor_boots.
        Item_from_armor_slot: armor_helmet
        # Set priority a item shall have (it used if several items share same slot)
        Priority: 0
        # if shall update buttons when menu open(my menu API have this suport).
        Update_Button: false
        # Time between updates.
        Update_Button_delay: 2
        # amount of items inside the menu (max 64 items).
        Amount: 1
        # old method to set modeldata or color (like for wool).
        Data: 1
        # new method to set modeldata.
        Modeldata: 1
        # Instead of use data for set colors, you can use this option.
        # Is made for old minecraft versions. Only needed if you set 
        # STAINED_GLASS in Icon instead of GREEN_STAINED_GLASS.
        Material_color: GREEN
        # If the item shall have glow effect (not work on all items (Minecraft limit)).
        Glow: true
        # if you want to open new menu with this button instead of use a command.
        # You need to type exactly right name, so big and small letters and symbols
        # Need to match the menu you try to open (if you use option have 1 menu for 
        # every file use the name on the file before .yml). 
        Menu_to_open: "menu"
        #Set rbg color for some items (like potions and fireworks), is in this order red;green,blue.
        Rpg: 38,192,21
        # Use this if you want set more complex data on fireworks (more an colors).
        FireWork_effect:
          #List of colors you want to set on item, use this format #,#,#. Is in this order red;green,blue.
          Colors:
            - "38,10,21"
            - "150,58,0"
          #List of fade colors on this item. 
          Fade_colors:
            - "38,10,21"
            - "150,58,0"
          # type of effect like BALL or CREEPER.
          Type: ball
          # if the item shall have flicker or not.
          Flicker: false
          # if the item shall have trail or not.
          Trail: true
        # when you use portions.
        Potion_effects:
        #Effect on the potion.
          Fast_digging:
            # time before effect get removed.
            duration: 5
            # how strong the effect shall be.
            amplifier: 5
        # enchants the item shall have.
        Enchantments:
          # the enchantment name (can be small or big letters).
          SILK_TOUCH:
            level: 1
            # If it shall bypass level restriction (like for example silk touch only have level 1,
            # but you can override that to any level you want).
            level_restriction: true
        # For banners, to set patterns on the banner. 
        # Support several patterns on same item.
        Banner_pattern:
          CIRCLE_MIDDLE: RED
        # Hide different data on a item (like enchants or effects).
        Hide_item_flags:
          -  HIDE_ENCHANTS
        Display_name: "&6Example name"
        Lore:
          - ""
          - "&4Example lore "   
```

## Setup for one menu in every file (it will use the file name to know the menu settings).
```yaml
Menus:
  # menu size
  Menu_Size: 36
  # menu title
  Menu_Title: "&1Main menu"
  # slots you want to use to add items inside (used intern in the plugin).
  FillSpace: 9-35
  # max amount of item on the page (if you not fill all slots and wants more pages).
  Max_Amount_Of_Items: 13
  # if it shall update buttons when menu open (my menu API have this suport).
  Update_Buttons: true
  # Time when shall update the buttons.
  Global_Buttons_Delay: 5 
  Menu_Items:
    # button/item name, need to be unique. 
    menu_button_1: 
      # the item type you can also use placeholders.
      Icon: STONE
      # If you want item from players main_hand or off-hand shall be displayed on this slot 
      # instead of the normal icon.
      Item_from_hand: main_hand
      # If you want a armorpiece shall show in this slot.
      # You can use armor_helmet,armor_chestplate,armor_leggings,armor_boots.
      Item_from_armor_slot: armor_helmet
      # Set priority a item shall have (it used if several items share same slot)
      Priority: 0
      # if shall update buttons when menu open(my menu API have this suport).
      Update_Button: false
      # Time between updates.
      Update_Button_delay: 2
      # amount of items inside the menu (max 64 items).
      Amount: 1
      # old method to set modeldata or color (like for wool).
      Data: 1
      # new method to set modeldata.
      Modeldata: 1
      # Instead of use data for set colors, you can use this option.
      # Is made for old minecraft versions. Only needed if you set 
      # STAINED_GLASS in Icon instead of GREEN_STAINED_GLASS.
      Material_color: GREEN
      # If the item shall have glow effect (not work on all items (Minecraft limit)).
      Glow: true
      # if you want to open new menu with this button instead of use a command.
      # You need to type exactly right name, so big and small letters and symbols
      # Need to match the menu you try to open (if you use option have 1 menu for 
      # every file use the name on the file before .yml). 
      Menu_to_open: "menu"
      #Set rbg color for some items (like potions and fireworks), is in this order red;green,blue.
      Rpg: 38,192,21
      # Use this if you want set more complex data on fireworks (more an colors).
      FireWork_effect:
        #List of colors you want to set on item, use this format #,#,#. Is in this order red;green,blue.
        Colors:
          - "38,10,21"
          - "150,58,0"
        #List of fade colors on this item. 
        Fade_colors:
          - "38,10,21"
          - "150,58,0"
        # type of effect like BALL or CREEPER.
        Type: ball
        # if the item shall have flicker or not.
        Flicker: false
        # if the item shall have trail or not.
        Trail: true
      # when you use portions.
      Potion_effects:
        # Effect on the potion.
        Fast_digging:
          # time before effect get removed.
          duration: 5
          # how strong the effect shall be.
          amplifier: 5
      # enchants the item shall have.
      Enchantments:
        # the enchantment name (can be small or big letters).
        SILK_TOUCH:
          level: 1
          # If it shall bypass level restriction (like for example silk touch only have level 1,
          # but you can override that to any level you want).
          level_restriction: true
      # For banners, to set patterns on the banner. 
      # Support several patterns on same item.
      Banner_pattern:
        CIRCLE_MIDDLE: RED
      # Hide different data on a item (like enchants or effects).
      Hide_item_flags:
        -  HIDE_ENCHANTS
      Display_name: "&6Example name"
      Lore:
        - ""
        - "&4Example lore "   
```