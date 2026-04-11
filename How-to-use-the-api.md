# You need add this part in your plugin. 

### For javascript support.
This is not needed any more, it will load needed libraries automatically.
You have however this plugin https://github.com/broken1arrow/NashornPlusAPI/releases 

### How you register and use it.
You register it and provide your main menu instance.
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
  ## How you open a menu
  This example using my menu library to open the menu and load the settings and buttons.  
  Link to my api https://github.com/broken1arrow/Utility-Library but should also work with your own menu API too.
 
  
  ```java
public class OpenMenuCommand implements CommandExecutor, TabCompleter {
    private final DeluxeMenu deluxeMenu = DeluxeMenu.getInstance();

    @Override
    public boolean onCommand(@Nonnull CommandSender sender, @Nonnull Command command, @Nonnull String label, @Nonnull String[] args) {
        // Kontrollera att det är en spelare som kör kommandot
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
            .onFailure(() -> System.out.println("Failed open menu"))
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
  
  ## How you use it with my menu api
  Link to my api https://github.com/broken1arrow/Utility-Library but should also work with your own menu API too.
  You start by create new instance of MenuSession() class and get all logic and data you need trough that class to create the menu.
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