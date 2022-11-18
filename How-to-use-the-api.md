# You need add this part in your plugin. 

### For javascript support.
This is not needed any more, it will load needed libs auto.
Use latest version of this plugin https://github.com/broken1arrow/NashornPlusAPI/releases 

### How you register and use it.
You register it and provide your main menu instance.
```java
	public class YourMainClass extends JavaPlugin {
  
private MenuCache menuYaml;

	@Override
	public void onEnable() {
		// this = your main class.
		// if you only want make one menu file set this to true, in other case put 
		// in the foldername and it will find all yml inside the folder (it will use the filenames as keys).
		if (Bukkit.getServer().getPluginManager().getPlugin("MenuSettingsApi") != null) {
			MenuDataRegister register = MenuSettingsAddon.getPLUGIN().registerPlugin(this, "your file name or foldername here", true);
			menuYaml = register.getMenuCache();
			menuYaml.reload();
		}
	}
           
		@Override
		public void onDisable() {
			// own code here
		}
		public static YourMainClass getInstance() {
			return YourMainClass.getPlugin(YourMainClass.class);
		}
    
	public MenuCache getMenuYaml() {
		return menuYaml;
	}
	}
  ```
  
  ## How you use it with my menu api
  Link to my api https://github.com/broken1arrow/MenuLibrary but should also work with your own menu.
  you create new instance of GetMenuButtonsData() class and get data from there.
  
  ```java
  public class testMenu extends MenuHolder {
	MenuSettings menuData;
	GetMenuButtonsData menuDatahelp;

	public testMenu(GetMenuButtonsData menuDatahelp) {
		this.menuDatahelp = menuDatahelp;
		menuData = menuDatahelp.getMenuSettings();
		setMenuSize(menuData.getMenuSize());
		setTitle(menuData.getMenuTitle());
		setMenuOpenSound(menuData.getSound() != null ? Sound.valueOf(menuData.getSound()) : null);
		setUpdateButtons(menuData.isUpdateButtons());
		setUpdateTime(menuData.getGlobalDelay());
	}

	@Override
	public MenuButton getButtonAt(int slot) {
		return getMenubutton(slot);
	}

	public MenuButton getMenubutton(int slot) {
		ButtonSettings buttonData = menuDatahelp.getButton(slot);
		if (buttonData == null) return null;

		if (buttonData.getButtonName().equals("custom_button")) {
			return new MenuButton() {
				@Override
				public void onClickInsideMenu(Player player, Inventory inventory, ClickType clickType, ItemStack itemStack, Object o) {
					player.teleport(player.getLocation().clone().add(1, 0, 0));
				}

				@Override
				public long updateTime() {
					return buttonData.getRefreshButtonTime();
				}

				@Override
				public boolean updateButton() {
					return buttonData.isUpdateButton();
				}

				@Override
				public ItemStack getItem() {
					return buttonData.getItemStack(getViewer());
				}
			};
		}
		return new MenuButton() {
			@Override
			public void onClickInsideMenu(Player player, Inventory inventory, ClickType clickType, ItemStack itemStack, Object o) {

				if (menuDatahelp.checkClickRequirements(buttonData, clickType)) {
					if (buttonData.isRefreshAllButtons())
						updateButtons();
					if (buttonData.isRefreshClickedButton())
						testMenu.this.updateButton(this);
				}
			}

			@Override
			public long updateTime() {
				return buttonData.getRefreshButtonTime();
			}

			@Override
			public boolean updateButton() {
				return buttonData.isUpdateButton();
			}

			@Override
			public ItemStack getItem() {
				return buttonData.getItemStack(getViewer());
			}
		};
	}
}
 
```