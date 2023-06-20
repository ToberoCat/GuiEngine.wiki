# Item
Example with every attribute:
```    
    <component type="item"
               id="item-comp"
               x="0"
               y="0"
               material="REDSTONE_BLOCK"
               name="§aMy Item"
               hidden="false"
               priority="NORMAL">
        <lore>First line</lore>
        <lore>Second</lore>
        <lore/>
        <lore>§aAnother one</lore>
        <on-click type="action">[message] A message for you</on-click>
        <on-click type="add">
            <!-- Add properties -->
        </on-click>
    </component>
```

- **Component Type:** Item - The component's type
- **Component ID:** item-comp - Id for the component
- **X** - Postion of the component on the X axis, starting from 0, ending at width - 1
- **Y** - Position of the component on the Y axis, starting from 0, ending at height -1
- **Material:** Set the items material
- **Name:** Set the items name
- **Hidden:** Set if the item should get hidden from rendering and events. Usefull for click actions
- **Priority:** Set the render and event priority

**Lore:** Set the item's description. Add as many items as you want. Each item corresponds to one line

**On-Click Actions:** Runs actions or functions on click. Set type to action for running actions. Most commonly used actions are: [message] <text>, [command] <console command>, [player] <player command>, [close]

# Embedded
Example with every attribute:
```    
<component type="embedded" 
           id="embedded" 
           x="0" 
           y="0" 
           width="9"
           height="1" 
           priority="NORMAL" 
           target-gui="separator"
           copy-air="true" 
           interactions="true"
           hidden="false"/>
```
id: The id of the component. Defaults to random id

x: The x position of the component. Defaults to 0

y: The y position of the component Defaults to 0

width: The width the embedded gui will receive for rendering. If smaller than target, then the items will get cut off. Required

height: The height the embedded gui will receive for rendering. If smaller than target, then the items will get cut off. Required

priority: The priority the component will have for events and rendering. Defaults to NORMAL

target-gui: The gui you want to render within the gui. Required

copy-air: Determines if the air slots from the other gui will get copied or not. Defaults to true

interactins: Allow / Disallow interactions with the slots in the gui. Defaults to true

hidden: Hide / Show the component. Defaults to false