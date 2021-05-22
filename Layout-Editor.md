## About
The Layout Editor is a fully functional GUI editor, modded into Minecraft, allowing you to edit the Ingame HUD like you would edit an image in the image editor of your choice.

It imitates its big editor siblings in many ways like shortcuts and menu design.

![1](https://user-images.githubusercontent.com/35544624/119243026-8ad05e80-bb63-11eb-9574-c19d893d4e2c.png)

## Where to find the Editor
You can find the Layout Editor in the [Customization Helper](./20x-Customization-Helper#bkmrk-layouts) menu bar.

## Using the Editor
Using the Layout Editor is just as simple as using Paint!

When you open the editor, you will see an editor window that should contain (mostly) all vanilla HUD elements.

### The Menu Bar
One of the most important menus in the editor is the menu bar at the top.

![2](https://user-images.githubusercontent.com/35544624/119243158-97a18200-bb64-11eb-9c52-9e4c8a86df8d.png)

#### Layout
The **Layout** tab contains everything related to the current layout.<br>
You can edit its properties, like setting special requirements for the layout to load, and **save** it.<br>
It can also be used to quickly switch between layouts without going back to the parent menu.

![layout](https://user-images.githubusercontent.com/35544624/119243194-dafbf080-bb64-11eb-93b3-15aa1b32d09c.png)

#### Edit
The **Edit** tab contains basic actions to manage your layout, like **copy/paste elements** or **undo/redo actions**!

![edit](https://user-images.githubusercontent.com/35544624/119243207-f8c95580-bb64-11eb-9655-05359bc93239.png)

#### Element
The **Element** tab contains everything related to what your layout contains - the layout elements.<br>
You can add new elements to your layout here and manage **deleted vanilla HUD elements**.

![element](https://user-images.githubusercontent.com/35544624/119243225-17c7e780-bb65-11eb-9323-70cedc9d233c.png)

### Layout Properties
You can find the layout properties by clicking on **Layout -> Properties** in the menu bar or by rightclicking the **blank** editor background.

This will open a context menu with settings to set special requirements for the layout to load and some HUD-related things like disabling the HUD vignette.

![background_rightclick](https://user-images.githubusercontent.com/35544624/111088671-99c5df80-8528-11eb-884f-10308bb2231a.png)

### Element Properties
Every element in your layout has its own properties. You can access these properties by **rightclicking** the element.<br>
Not all types of elements have the same properties.

![element_properties](https://user-images.githubusercontent.com/35544624/111088664-97fc1c00-8528-11eb-835f-cf27ca3fa595.png)

## Understanding Element Orientations
Every element in your layout has an orientation.<br>
By default, this is always the `top-left` orientation for all elements you've added to a layout and always the `original` orientation for vanilla (and mod) buttons that were already part of the menu.

You can change the orientation of an element by rightclicking it and clicking on **Set Orientation**.

![set_orientation](https://user-images.githubusercontent.com/35544624/111090381-d21cec00-852f-11eb-9e3d-52e72ae83895.png)

Your element will then be moved to the origin point of your choosen orientation, which shows you from where the element's position will be calculated.<br>
It depends on its orientation how an element will act when resizing the window. You can easily **test this by resizing the editor window**.

If your element should always be near the bottom-right area of the menu, you should choose the `bottom-right` orientation for it.<br>
If it should be centered in the middle of the screen, try the `mid-centered` orientation.

The best way to understand the real behavior of orientations is by trying out different orientations for elements and resize the window.

## Handling Stacked Elements
Sometimes, multiple elements will be on the same position, making it impossible to reach the one at the bottom.

Every element in the editor has its own "height level", let's call it "layer".<br>
You will not really recognize this until you need it.

By rightclicking an element stack and clicking on the **Choose Layer** button, you will be able to choose between every element at the position of your mouse.

![layers](https://user-images.githubusercontent.com/35544624/111090674-d4cc1100-8530-11eb-989a-0d0e96b08728.png)

## Shortcuts
The Layout Editor has some very useful and well known shortcuts to quickly navigate through it.

### CTRL + Z
This shortcut will **undo** the last thing you've changed in the layout.

### CTRL + Y
This shortcut will **redo** the last step if you've previously used the **CTRL + ALT + Z** shortcut.

### CTRL + S
This one will save your layout.

### CTRL + C
Pressing this shortcut will copy the selected elements.

### CTRL + V
This shortcut will paste copied elements to the layout. This can also be used to copy elements to a new layout.

### DEL
When an object is focused, you can press **DEL** to quickly delete the object.

### Arrow Keys
You can move focused objects by using the arrow keys.

### SHIFT-Click
When pressing **SHIFT** while resizing an object, it will be resized by its aspect ratio.

### CTRL-Click on Elements
Pressing **CTRL** while clicking on elements will allow you to select multiple elements at once (group select), to move them all together by using the **arrow keys** or changing their properties by rightclicking them.