![Interpreters](https://github.com/ToberoCat/GuiEngine/assets/67831042/e07e30e0-26a7-4458-aa4c-9bbb233881d6)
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
# Interpreters

Interpreters are the hearth of gui engine. They are the ones responsible for showing the XML in an appropriate gui.

## Common interpreter properties

- All interpreters support components
- Each interpreter supports the following the load and render functions.

## Sizeable interpreter

>This interpreter is pretty flexible. It allows creating chest guis of any size

Id: default
Attributes:
- width - Required. Set the width of the component. This will only have effect when the gui is being embedded
- height - Required. The height of the gui. This sets the row of slots
- title - Required. The title the gui will have
- implicit-update - Optional. This defaults to true. When set to true, each time the gui is being rendered, compute functions will be computed again. This might make sense to turn off when your gui doesn't have any compute functions that should change between gui sessions, to save processing power

## Anvil Interpreter

>Opens a anvil gui

![image](https://github.com/ToberoCat/GuiEngine/assets/67831042/c030f6e6-8f9c-43ba-ba98-3151de122320)

Id: anvil
Attributes:
- title - Required. Set the title of the anvil gui.
- implicit-update - Optional. This defaults to true. When set to true, each time the gui is being rendered, compute functions will be computed again. This might make sense to turn off when your gui doesn't have any compute functions that should change between gui sessions, to save processing power

## Chest Interpreter

>Opens a chest gui. It will always have a width of 9 and height of 3

Id: chest
Attributes:
- title - Required. Set the title of the gui.
- implicit-update - Optional. This defaults to true. When set to true, each time the gui is being rendered, compute functions will be computed again. This might make sense to turn off when your gui doesn't have any compute functions that should change between gui sessions, to save processing power

## Dispenser Interpreter

>Opens a dispenser gui. It will always have a width of 3 and height of 3

![image](https://github.com/ToberoCat/GuiEngine/assets/67831042/0ad2708b-c953-4491-82ee-8bf859b9f42a)

Id: dispenser
Attributes:
- title - Required. Set the title of the gui.
- implicit-update - Optional. This defaults to true. When set to true, each time the gui is being rendered, compute functions will be computed again. This might make sense to turn off when your gui doesn't have any compute functions that should change between gui sessions, to save processing power

Example:
```xml
<gui interpreter="dispenser" title="§eDispenser Interpreter">
    <component type="item" material="IRON_BLOCK" name="§eBack">
        <on-click type="action">[container:previous]</on-click>
    </component>
</gui>
```

## Enchanting Interpreter

>Opens a enchanting gui

Id: enchanting
Attributes:
- title - Required. Set the title of the gui.
- implicit-update - Optional. This defaults to true. When set to true, each time the gui is being rendered, compute functions will be computed again. This might make sense to turn off when your gui doesn't have any compute functions that should change between gui sessions, to save processing power

## Furnace Interpreter

>Opens a furnace gui

![image](https://github.com/ToberoCat/GuiEngine/assets/67831042/2e37f0aa-cc4c-46c6-b17b-750bc573aa05)


Id: furnace
Attributes:
- title - Required. Set the title of the gui.
- implicit-update - Optional. This defaults to true. When set to true, each time the gui is being rendered, compute functions will be computed again. This might make sense to turn off when your gui doesn't have any compute functions that should change between gui sessions, to save processing power

## Workbench Interpreter

>Opens a workbench gui

![image](https://github.com/ToberoCat/GuiEngine/assets/67831042/5218fc58-d0ee-4789-b43d-bc016593d9c4)

Id: workbench
Attributes:
- title - Required. Set the title of the gui.
- implicit-update - Optional. This defaults to true. When set to true, each time the gui is being rendered, compute functions will be computed again. This might make sense to turn off when your gui doesn't have any compute functions that should change between gui sessions, to save processing power 