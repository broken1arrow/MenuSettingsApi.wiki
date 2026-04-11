# Getting Started
To use this system in your plugin, you need to register your plugin and provide your main menu instance.
> Note:
> JavaScript support no longer requires manual setup. Required libraries are now loaded automatically.
> If you still need extended JavaScript functionality, you can use: https://github.com/broken1arrow/NashornPlusAPI/releases 

### Registering Your Plugin
Register your plugin using the API and configure how menus should behave:
```java

public class DeluxeMenu extends JavaPlugin {
    private static DeluxeMenu deluxeMenu;
    private MenuCache menuYaml;
    private MenuDataRegister register;

    @Override
    public void onEnable() {
        deluxeMenu = this;
        if (Bukkit.getServer().getPluginManager().getPlugin("MenuSettingsApi") != null) {
            register = MenuSettingsAddon.getPLUGIN().registerPlugin(this, "menus/*", menuRegistrationConfig -> {
                menuRegistrationConfig.setOneFile(false);
                menuRegistrationConfig.setGenerateDefaultFiles(true);
                menuRegistrationConfig.setActionHandler((menuAction, menuName, menuSession) -> {
                    if (menuAction == MenuAction.OPEN) {
                        new MenuGeneral(menuSession).menuOpen(menuSession.getViewer());
                    } else {
                        menuSession.getViewer().closeInventory();
                    }
                });
            });
            menuYaml = register.getMenuCache(this);
            register.reloadConfigs(this);
        }
        //Don't forget you must register your command in plugin.yml
        OpenMenuCommand menuCommand = new OpenMenuCommand();
        PluginCommand command = getCommand("menu");
        if(command != null) {
          command.setExecutor(menuCommand);
          command.setTabCompleter(menuCommand);
        }
        //if using my menuAPI
        //new RegisterMenuAPI(this);
    }

    public static DeluxeMenu getInstance() {
        return deluxeMenu;
    }

    public MenuCache getMenuYaml() {
        return menuYaml;
    }

    public void reloadConfigsMenu() {
        register.reloadConfigs(this);
    }
 }
  ```
  ## Opening a Menu
This example demonstrates how to open a menu using a command. It loads menu settings and buttons dynamically.
 
  
  ```java
public class OpenMenuCommand implements CommandExecutor, TabCompleter {
    private final DeluxeMenu deluxeMenu = DeluxeMenu.getInstance();

    @Override
    public boolean onCommand(@Nonnull CommandSender sender, @Nonnull Command command, @Nonnull String label, @Nonnull String[] args) {
        // Ensure the sender is a player
        if (!(sender instanceof Player)) {
            sender.sendMessage("Only players can run this command.");
            return true;
        }

        Player player = (Player) sender;

        if (args.length == 0) {
            return false;
        }

        MenuSession menuButtonsData = new MenuSession(deluxeMenu, args[0], player);
        
        menuButtonsData.checkOpenRequirements("your-bypass-permission", resultHandler -> resultHandler
            .onSuccess(() ->  new MenuGeneral(menuButtonsData).menuOpen(player))
            .onFailure(() -> System.out.println("Failed to open menu"))
        );
        return true;
    }

    @Override
    public List<String> onTabComplete(@Nonnull CommandSender sender, @Nonnull Command command, @Nonnull String alias, @Nonnull String[] args) {
        if (args.length == 1) {
            return new ArrayList<>(deluxeMenu.getMenuYaml().getMenuCache().keySet());
        }
        return new ArrayList<>();
    }
}
 ```
  
  ## Using It With the Menu API
You can use this system together with the Menu API (or your own implementation).
Start by creating a `MenuSession` instance, which provides all necessary data and logic to build your menu.
The library used in this example can be found here: https://github.com/broken1arrow/Utility-Library, It includes a menu module that is used in the example below.
 
  ```java
public class MenuGeneral extends MenuHolder {

    MenuSettings menuData;
    MenuSession buttonsData;
    int refreshTime;
    private int counters;

    public MenuGeneral(@Nonnull final MenuSession buttonsData) {
        this.buttonsData = buttonsData;
        menuData = buttonsData.getMenuSettings();
        setMenuSize(menuData.getMenuSize());
        setTitle(menuData.getMenuTitle());
        setMenuOpenSound(menuData.getSound() != null ? Sound.valueOf(menuData.getSound()) : null);
        setUpdateTime(menuData.getGlobalDelay());
        setFullyRefreshButtons(true);
    }


    @Override
    public MenuButton getButtonAt(int slot) {
        @Nullable ButtonContext buttonContext = buttonsData.getButton(slot);
        if (buttonContext == null) {
            return null;
        }
        ButtonSettings buttonData = buttonContext.getButtonSettings();
        if (buttonData.getButtonName().equals("custom_button")) {
            return new MenuButton() {

                @Override
                public void onClickInsideMenu(@Nonnull Player player, @Nonnull Inventory menu, @Nonnull ClickType click, @Nonnull ItemStack clickedItem) {
                    player.teleport(player.getLocation().clone().add(1, 0, 0));
                }

                @Override
                public long setUpdateTime() {
                    return buttonData.getRefreshButtonTime();
                }

                @Override
                public boolean shouldUpdateButtons() {
                    return buttonData.isUpdateButton();
                }

                @Override
                public ItemStack getItem() {
                    return buttonContext.getItemStack();
                }
            };
        }
        return new MenuButton() {
            @Override
            public void onClickInsideMenu(@Nonnull Player player, @Nonnull Inventory menu, @Nonnull ClickType click, @Nonnull ItemStack clickedItem) {
                ButtonSettings buttonData = buttonContext.getButtonSettings();
                buttonContext.handleClick(click, (resultHandler) -> resultHandler.onSuccess(() -> {
                    if (menuData.isRefreshAll())
                        updateButtons();
                    if (buttonData.isRefreshClickedButton()) {
                        updateButton(this);
                    }
                }).onFailure(() -> System.out.println("resultHandler.onFailure")));
            }

            @Override
            public long setUpdateTime() {
                return buttonData.getRefreshButtonTime() <= 0 ? -1 : buttonData.getRefreshButtonTime();
            }

            @Override
            public boolean shouldUpdateButtons() {
                return buttonData.getRefreshButtonTime() > 0 || menuData.getGlobalDelay() > 0;
            }

            @Override
            public ItemStack getItem() {
                ItemStack itemStack = buttonContext.getItemStack();
                return itemStack;
            }
        };
    }
}
```