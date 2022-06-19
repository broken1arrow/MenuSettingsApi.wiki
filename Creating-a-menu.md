## Example how you can create menu in the yml file.
 Creating a menu
```yaml
Menus:
  ######################################################
  # menu name.
  Main_Menu:
    Menu_Size: 36
    Menu_Title: "&1Main menu"
    # slots you want to use to add items inside.
    FillSpace: 9-35
    # max amount of item on the page (if you not fill all slots and wants more pages).
    Max_Amount_Of_Items: 13
    Update_Buttons: true
    Delay: 5
    Open_requirement:
      Requirement:
        Permission:
          type: has permission
          input: "something.test"
        Money:
          type: has money
          amount: 50
    # menu key for all items in the menu (don´t change this name).
    Menu_Items:
      # one menu item.
      Menu_Icon:
        Glow: true
        Slot: 11
        Icon: SUNFLOWER
        View_requirement:
          Requirement:
            Something:
              type: has permission
              permission: "something.test"
              success_commands:
                - "command 1"
              deny_commands:
                - "command 1"
          # currently only work on click actions.
          deny_commands:
            - "command 1"
        Display_name: "&6Example item"
        Lore:
          - ""
          - "&4Example lore"
        # This is all diffrent requirement checks you
        # can use to check diffrent clicks.
        #
        # Right_click_requirement:
        # Shift_left_click_requirement:
        # Shift_right_click_requirement:
        # Left_click_requirement:
        # Middle_click_requirement:
        Click_requirement:
          Requirement:
            something:
              type: has permission
              output: "test"
              success_commands:
                - "command 1"
              deny_commands:
                - "command 1"
        Click_commands:
          - "[message] &6Anny button trigger this"
        Left_click_commands:
          - "[message] &7Left click"
        Right_click_commands:
          - "[message] &4Right click"
        Left_shift_click_commands:
          - "[message] &4Left and shift click"
        Right_shift_click_commands:
          - "[message] &4Right and shift click "
        Middle_click_commands:
          - "[message] &7Middle click"

      
```