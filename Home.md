Welcome to the MenuSettingsApi wiki!

## Import with Maven
This is temporary. Will try fix better way to import the api.

```	
	<repositories>
		<repository>
		    <id>jitpack.io</id>
		    <url>https://jitpack.io</url>
		</repository>
	</repositories>
```

```
	<dependency>
	    <groupId>com.github.broken1arrow</groupId>
	    <artifactId>MenuSettingsApi</artifactId>
	    <version>Type version</version>
            <scope>provided</scope>
	</dependency>
```
## Import with Gradle
```	
	allprojects {
		repositories {
			...
			maven { url 'https://jitpack.io' }
		}
	}
```

```
	dependencies {
	        implementation 'com.github.broken1arrow:MenuSettingsApi:Type version'
	}
```

## Hex/RGB
For 1.16 and newer you use `<#55F758>` for normal hex and `<#5e4fa2:#f79459>` for gradient. Planed to add [adventure](https://docs.adventure.kyori.net/minimessage/format.html) support (but that will only work for chat, because i also need keep spigot support (spigot use still string on items)).

## Useful links 
* [Vault](https://www.spigotmc.org/resources/vault.34315/)
* [PlaceholderAPI](https://www.spigotmc.org/resources/placeholderapi.6245/)
* [Material](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/Material.html)
* [Enchantments](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/enchantments/Enchantment.html)
* [Dye color](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/DyeColor.html)
* [Banner pattern](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/block/banner/PatternType.html)
* [Potion Effects](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/potion/PotionEffectType.html)
* [Sound](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/Sound.html)