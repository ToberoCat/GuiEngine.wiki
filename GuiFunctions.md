![Functions](https://github.com/ToberoCat/GuiEngine/assets/67831042/6d1eb1d8-0916-456e-a9c4-712e4eed9d30)
<div align="center">
  
[![Javadoc](https://img.shields.io/badge/JavaDoc-Online-green)](https://ToberoCat.github.io/GuiEngine/javadoc/)
[![](https://jitpack.io/v/ToberoCat/GuiEngine.svg)](https://jitpack.io/#ToberoCat/GuiEngine)
[![ToberoCat - GuiEngine](https://img.shields.io/static/v1?label=ToberoCat&message=GuiEngine&color=%23FEDD58&logo=github)](https://github.com/ToberoCat/GuiEngine "Go to GitHub repo")
[![Donate PayPal](https://img.shields.io/badge/Donate-PayPal-green.svg?logo=paypal&style=flat-square)](https://www.paypal.com/donate/?hosted_button_id=BGB6QWR886Q6Y)
[![stars - GuiEngine](https://img.shields.io/github/stars/ToberoCat/GuiEngine?style=social)](https://github.com/ToberoCat/GuiEngine)
[![forks - GuiEngine](https://img.shields.io/github/forks/ToberoCat/GuiEngine?style=social)](https://github.com/ToberoCat/GuiEngine)
[![GitHub release](https://img.shields.io/github/release/ToberoCat/GuiEngine?include_prereleases=&sort=semver&color=%23FEDD58)](https://github.com/ToberoCat/GuiEngine/releases/)
[![issues - GuiEngine](https://img.shields.io/github/issues/ToberoCat/GuiEngine)](https://github.com/ToberoCat/GuiEngine/issues)
[![SpigotMain - GuiEngine](https://img.shields.io/badge/Spigot-GuiEngine-orange)](https://www.spigotmc.org/resources/guiengine-%E2%9C%A8-craft-unlimited-guis-effortlessly-%E2%9C%A8-1-16-1-20-1-api.109983/ "Spigot GuiEngine page")

</div>

***

# Functions

GuiEngine suppots a vast varitiy of functions by default. GuiFunctions are a great way to make your guis interactable.

## Types

GuiEngine supports two different types of gui functions:
- Compute Functions - These functions are designed to be placed into your gui file. They'll then get replaced by computed values when parsing for the gui for a player. These are basically placeholders, able specialize the returned values on the player. They typically look like this: `{@my.permission}`
- Call Functions - Call functions on the other hand can't be placed anywhere. They're only allowed in `on-` sections. A typical call function would look like this: `<on-click type="...">...</on-click>`.

## Compute Functions

### Component property function

> This function allows you to access values from your components. This can be used to for example display the currently selected page.

Usage: `{#id.method}` - The id is the id of the compont you want to target. Method is the property you want to access. You can find the properties for each component in the Component documentation.

Example Usage (Not functional): 
```xml
<component type="paged" id="container"/>
<component type="item" material="GRASS" name="§ePage {#container.getSelectedPage}"/> <!-- getSelectedPage might be outdated, check pagecomponent doc -->
```

### Permission function

> This function is used to return true or false, depending on a permission check.

Usage: `{@guinegine.reload}` Everything after the @ is already the permission you want to check for. Returns true if the user has the permission
Negated Usage: `{!@guiengine.reload}` Checks if the user does not have the permission. Returns true if they don't.

Example usage:
```xml
    <component type="item" y="3" x="1" name="§eReload" hidden="{!@guiengine.reload}">
        <head-texture>eyJ0ZXh0dXJlcyI6eyJTS0lOIjp7InVybCI6Imh0dHA6Ly90ZXh0dXJlcy5taW5lY3JhZnQubmV0L3RleHR1cmUvZWNkOGNiNGY5OWJhOTQxNDJhYmY1NWY2MzRiZTdiNjk1YzcwZmJhMGQyYjA3NjVjYTg4YmM4ZTJlZWE0NjYzNiJ9fX0=</head-texture>
        <on-click type="action">[player] guiengine reload</on-click>
    </component>

    <component type="item" y="3" x="1" name="§cReload" material="BARRIER" hidden="{@guiengine.reload}">
        <lore/>
        <lore>§7You are not permitted</lore>
        <lore>§7to reload guiengine</lore>
    </component>
```

## Call functions

### 