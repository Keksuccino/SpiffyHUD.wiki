## About

FancyHud contains some neat little tools for modders!

The API allows you to add your own dynamic (session-specific) text values, new HUD elements and even vanilla-like HUD elements that will be part of the HUD by default.

**It also allows you to get the current sizes and positions of vanilla HUD elements, which is extremely useful when trying to add support for FancyHud to other HUD mods.**

> **NOTE**: To use the API, you need to add FancyHud and Konkrete as libraries to your classpath.<br>
You can download deobfuscated (dev) versions from CurseForge.<br>
Just click on the normal download and download the additional file starting with `dev_`.

## Custom Dynamic Text Values

Dynamic text values (aka. session-specific values) are placeholders you can put into text elements.<br>
These placeholders get replaced with real values later, so it's possible to add, for example, a text element that always shows the current player health.

FancyHud already contains a lot of default values, but there's always more you can do with it, right?

That's why FH has API tools to easily add your own dynamic text values via your own mod.

### Adding Values

To add a new value to the mod, you need to register it to the `de.keksuccino.fancyhud.api.DynamicValueRegistry`.

> **NOTE**: It doesn't really matter at what point you register values, but try to only register them at mod init.

The two example values added in the code below will both show the current millisecond system time later.<br>
The value gets updated every tick.

<details>
<summary><b>CLICK TO EXPAND EXAMPLE CODE</b></summary>

```java
public static void registerDynamicValues() {

    DynamicValueRegistry r = DynamicValueRegistry.getInstance();

    //The unique value key. Should be as short as possible, but still unique.
    //It's not possible to register two values with the same key.
    String valueKey = "uniqueid";

    //This display name is shown in the layout editor to describe the value.
    String valueDisplayName = "Some Custom Value";

    //The category of this value. Values with the same category string will be in the same category (no shit Sherlock)
    String valueCategory = "My Custom Values";

    //Registering the value to the DynamicValueRegistry
    r.registerValue(valueKey, valueDisplayName, valueCategory, (v) -> {

        //This is the actual content of your value. This is called every render tick to update the value.
        //In this example, the value will always show the system's current millisecond time.
        return "" + System.currentTimeMillis();

    });

    //Registering another value.
    r.registerValue("anotherid", "Another Cool Value", valueCategory, (v) -> {

        return "" + System.currentTimeMillis();

    });

}
```
</details>

![custom_dynamic_values_1](https://user-images.githubusercontent.com/35544624/119274914-9333a280-bc12-11eb-8957-58db17d325c8.png)

## Custom HUD Elements [Non-Vanilla]

One of the most powerful things you can do with the API is adding your very own HUD elements, internally known as **customization items** for non-vanilla elements.<br>
These items can later be added like normal FancyHud elements (text, images, etc.).

### Creating a new Item

To create a new customization item, you should start with making a subclass of `de.keksuccino.fancyhud.api.item.CustomizationItem`.

This is your actual item. It contains everything important for both the [layout editor](./Layout-Editor) and the real ingame HUD.

The example item in the code below is a simple colored rectangle.<br>
It's green by default and has properties to change it to red (can be toggled ingame).<br>
It also has a changeable label to show how user text inputs can be handled.

<details>
<summary><b>CLICK TO EXPAND EXAMPLE CODE</b></summary>

```java
package de.keksuccino.fancyhud;

import java.awt.Color;
import java.util.HashMap;
import java.util.Map;

import com.mojang.blaze3d.matrix.MatrixStack;
import com.mojang.blaze3d.systems.RenderSystem;

import de.keksuccino.fancyhud.api.item.CustomizationItem;
import de.keksuccino.fancyhud.api.item.CustomizationItemContainer;
import de.keksuccino.fancyhud.api.item.CustomizationItemLayoutElement;
import de.keksuccino.fancyhud.customization.helper.ui.content.FHContextMenu;
import de.keksuccino.fancyhud.customization.helper.ui.popup.FHTextInputPopup;
import de.keksuccino.konkrete.gui.content.AdvancedButton;
import de.keksuccino.konkrete.gui.screens.popup.PopupHandler;
import de.keksuccino.konkrete.properties.PropertiesSection;
import net.minecraft.client.Minecraft;

public class ExampleCustomizationItem extends CustomizationItem {

	public boolean isRedColor = false;
	public String label = null;
	
	public ExampleCustomizationItem(PropertiesSection props, CustomizationItemContainer container) {
		super(props, container);
		
		//Check for the "redcolor" property to set the background color
		String redC = props.getEntryValue("redcolor");
		if ((redC != null) && redC.equalsIgnoreCase("true")) {
			this.isRedColor = true;
		}
		
		//Check for the "label" property to set our label string
		this.label = props.getEntryValue("label");
		
	}

	@Override
	public void onInitEditor(CustomizationItemLayoutElement layoutElement, FHContextMenu rightclickContextMenu) {
		
		//Will add a separator at this position in the context menu (small line between entries)
		rightclickContextMenu.addSeparator();
		
		//Adding a simple boolean switch button to the item's context menu to change the isRedColor variable
		String buttonLabelString = "Red Color: §aOn";
		if (!this.isRedColor) {
			buttonLabelString = "Red Color: §cOff";
		}
		AdvancedButton toggleColorButton = new AdvancedButton(0, 0, 0, 0, buttonLabelString, (press) -> {
			if (this.isRedColor) {
				this.isRedColor = false;
				((AdvancedButton)press).setMessage("Red Color: §cOff");
			} else {
				this.isRedColor = true;
				((AdvancedButton)press).setMessage("Red Color: §aOn");
			}
		});
		toggleColorButton.setDescription("This is a button tooltip.");
		rightclickContextMenu.addContent(toggleColorButton);
		
		//Adding a button to change the value of the label variable.
		//The button will open a popup to input the label.
		AdvancedButton setLabelButton = new AdvancedButton(0, 0, 0, 0, "Set Label", (press) -> {
			FHTextInputPopup p = new FHTextInputPopup(new Color(0, 0, 0, 0), "Set Label", null, 240, (callback) -> {
				if (callback != null) {
					this.label = callback;
				}
			});
			if (this.label != null) {
				p.setText(this.label);
			}
			PopupHandler.displayPopup(p);
		});
		setLabelButton.setDescription("This is another button tooltip.");
		rightclickContextMenu.addContent(setLabelButton);
		
	}

	@Override
	public Map<String, String> getProperties() {
		
		Map<String, String> m = new HashMap<String, String>();
		
		//Save the isRedColor variable to the "redcolor" property
		if (this.isRedColor) {
			m.put("redcolor", "true");
		}
		
		//Save the "label" variable to the "label" property
		if (this.label != null) {
			m.put("label", this.label);
		}
		
		return m;
		
	}

	//Here the item gets rendered to the HUD
	@Override
	public void render(MatrixStack matrix) {
		
		RenderSystem.enableBlend();
		
		//Setting the correct render color depending on the custom property variable
		Color c = new Color(61, 235, 52, 100);
		if (this.isRedColor) {
			c = new Color(255, 0, 34, 100);
		}
		
		//Rendering the item (simple colored rectangle)
		fill(matrix, this.getPosX(), this.getPosY(), this.getPosX() + this.width, this.getPosY() + this.height, c.getRGB());
		
		//Rendering the label string if it's not null
		if (this.label != null) {
			drawString(matrix, Minecraft.getInstance().fontRenderer, this.label, this.getPosX() + 5, this.getPosY() + 5, Color.WHITE.getRGB());
		}
		
		RenderSystem.disableBlend();
		
	}

}

```
</details>

### Adding the Item

Now you have your `CustomizationItem`, but that's not enough to add it to the mod.

You need one more subclass. Create a subclass of `de.keksuccino.fancyhud.api.item.CustomizationItemContainer`.<br>
This container's main purpose is to create instances of your new item and to give the item a unique ID and a display name.

<details>
<summary><b>CLICK TO EXPAND EXAMPLE CODE</b></summary>

```java
package de.keksuccino.fancyhud;

import de.keksuccino.fancyhud.api.item.CustomizationItem;
import de.keksuccino.fancyhud.api.item.CustomizationItemContainer;
import de.keksuccino.konkrete.properties.PropertiesSection;

public class ExampleCustomizationItemContainer extends CustomizationItemContainer {

	public ExampleCustomizationItemContainer() {
		//First argument is the unique item identifier and the second one is the display name you see in the editor later.
		super("keksuccino.some.example.item", "Example Item");
	}

	//Called when the button to create a new instance of this item is pressed in the editor.
	//This is a blank/not customized instance.
	@Override
	public CustomizationItem createNew() {
		
		//Here you need to create and return a default instance of your item with every important value set, so it can be rendered.
		PropertiesSection emptyProps = new PropertiesSection("customization");
		ExampleCustomizationItem i = new ExampleCustomizationItem(emptyProps, this);
		i.width = 60;
		i.height = 60;
		i.label = "Default Label";
		
		return i;
		
	}

	//This is used to create the customized instances of items you see in the real/final HUD.
	@Override
	public CustomizationItem constructWithProperties(PropertiesSection properties) {
		
		//Here you're returning a new instance of your item that you've created earlier.
		return new ExampleCustomizationItem(properties, this);
		
	}

}

```
</details>

Now you can register your new item to the mod by using the `de.keksuccino.fancyhud.api.item.CustomizationItemRegistry`.

It's recommended to register the item using Konkrete's PostLoadingEvent system, because registering it too early could cause problems.

<details>
<summary><b>CLICK TO EXPAND EXAMPLE CODE</b></summary>

```java
//Constructor of your mod's main class
public ExampleMod() {

    Konkrete.addPostLoadingEvent("examplemodid", this::onClientSetup);

}

//Method with everything you want to load and initialize in the post mod loading phase
private void onClientSetup() {

    //Here you're registering your item container to the CustomizationItemRegistry
    CustomizationItemRegistry.getInstance().register(new ExampleCustomizationItemContainer());

}
```
</details>

Now you have your own customization item added to FancyHud!

![custom_customization_item_1](https://user-images.githubusercontent.com/35544624/119274916-93cc3900-bc12-11eb-8568-26391c67dbd5.png)

## Custom Vanilla-Like HUD Elements

Vanilla-like HUD elements will be part of the HUD by default, just like every other vanilla HUD element.<br>
No active layout is needed to show them.

The process for adding vanilla-like HUD elements has some things in common with adding customization items, but it's mostly different and should be seen as different process. This will save you from getting confused between adding vanilla-like elements and customization items.

> **NOTE**: Vanilla-like elements are internally called "HUD elements", to separate them better from customization items.

> **NOTE**: You can use the following process to create "dummy" elements for your own HUD mod and only get the current size, position, etc. from it and sync it with your HUD code. That way you don't need to copy your whole code to the FancyMenu extension.

### Creating the HUD Element

The first thing you should do is creating a subclass of `de.keksuccino.fancyhud.customization.rendering.ingamehud.hudelements.IngameHudElement`.

Other than `CustomizationItem`s, the `IngameHudElement` will only render your element and will not handle properties and other editor-related stuff.<br>
That's mainly because, other than customization items, there's only one single instance of your HUD element.<br>
No new instance will be created when resizing the window and when doing other updates to the HUD, only it's position and other values will be updated.

<details>
<summary><b>CLICK TO EXPAND EXAMPLE CODE</b></summary>

```java
package de.keksuccino.fancyhud;

import java.awt.Color;

import com.mojang.blaze3d.matrix.MatrixStack;
import com.mojang.blaze3d.systems.RenderSystem;

import de.keksuccino.fancyhud.customization.rendering.ingamehud.CustomizableIngameGui;
import de.keksuccino.fancyhud.customization.rendering.ingamehud.hudelements.IngameHudElement;
import net.minecraft.client.Minecraft;

public class ExampleCustomVanillaElement extends IngameHudElement {

	//A custom property variable that can be customized
	public boolean isRedColor = false;
	
	public ExampleCustomVanillaElement() {
		//Casting the ingameGUI to it's real class should always work, but if you get a cast exception,
		//you're probably trying to register elements way too early.
		super((CustomizableIngameGui) Minecraft.getInstance().ingameGUI);
	}

	@Override
	public void render(MatrixStack matrix, int scaledWidth, int scaledHeight, float partialTicks) {
		
		//Add this. Important for being able to hide the element via customizations.
		if (this.visible) {
			
			RenderSystem.enableBlend();
			
			//Setting the correct render color depending on the custom property variable
			Color c = new Color(61, 235, 52, 100);
			if (this.isRedColor) {
				c = new Color(255, 0, 34, 100);
			}
			
			//Rendering the element (simple colored rectangle)
			fill(matrix, this.x, this.y, this.x + 50, this.y + 50, c.getRGB());
			
			RenderSystem.disableBlend();
			
		}
		
	}

}

```
</details>

Now you need a subclass of `de.keksuccino.fancyhud.api.hud.HudElementContainer`.<br>
This container is a bit similar to the `CustomizationItemContainer`, but it handles more things for vanilla-like elements.

Other than customization items, you need to store customizations in extra values instead of directly applying it to to the element.<br>
This is important, because the element needs to be able to reset itself instead of just creating a new instance of it.

You should store customizations of the element in the `HudElementContainer`, like I did with the `isRedColor` variable in the example code below.

<details>
<summary><b>CLICK TO EXPAND EXAMPLE CODE</b></summary>

```java
package de.keksuccino.fancyhud;

import java.util.HashMap;
import java.util.Map;

import de.keksuccino.fancyhud.api.hud.CustomVanillaCustomizationItem;
import de.keksuccino.fancyhud.api.hud.CustomVanillaLayoutElement;
import de.keksuccino.fancyhud.api.hud.HudElementContainer;
import de.keksuccino.fancyhud.customization.helper.ui.content.FHContextMenu;
import de.keksuccino.konkrete.gui.content.AdvancedButton;
import de.keksuccino.konkrete.properties.PropertiesSection;

public class ExampleCustomVanillaElementContainer extends HudElementContainer {

	//A property cache variable to change the color of the element.
	//Don't confuse this with the isRedColor variable of our IngameHudElement.
	//This is the cached value. The actual value of the element is set to this cached value later.
	public boolean isRedColor = false;
	
	public ExampleCustomVanillaElementContainer() {
		//The last 5 arguments are for setting the default size, orientation and position for this element,
		//because it is part of the HUD by default, even if there are not layouts to set its position.
		super("fancyhud.test.cusvanillaelement", new ExampleCustomVanillaElement(), "Test Element", 50, 50, "bottom-left", 10, -10);
	}

	@Override
	public void onResetElement() {
		
		//Resetting the cached custom property value to the default value (Don't reset values of the actual element here!)
		this.isRedColor = false;
		
	}
	
	@Override
	public void onUpdateElement(PropertiesSection properties) {
		
		//Applying customizations made to our cached isRedColor property variable here.
		//Don't reset the value here! Only update it if the input value is not the default value!
		String redColor = properties.getEntryValue("redcolor");
		if ((redColor != null) && redColor.equalsIgnoreCase("true")) {
			this.isRedColor = true;
		}
		
	}

	@Override
	public void onInitEditor(CustomVanillaLayoutElement layoutElement, FHContextMenu rightclickContextMenu) {
		
		//Will add a separator at this position (small line between entries)
		rightclickContextMenu.addSeparator();
		
		//Adding a simple boolean switch button to the element's context menu to change the isRedColor property cache variable
		String buttonLabelString = "Red Color: §aOn";
		if (!this.isRedColor) {
			buttonLabelString = "Red Color: §cOff";
		}
		AdvancedButton contextEntryButton = new AdvancedButton(0, 0, 0, 0, buttonLabelString, (press) -> {
			if (this.isRedColor) {
				this.isRedColor = false;
				((AdvancedButton)press).setMessage("Red Color: §cOff");
			} else {
				this.isRedColor = true;
				((AdvancedButton)press).setMessage("Red Color: §aOn");
			}
		});
		contextEntryButton.setDescription("This is a button tooltip.");
		rightclickContextMenu.addContent(contextEntryButton);
		
	}
	
	@Override
	public void onTick(CustomVanillaCustomizationItem item) {
		
		//Don't override this completely! The parent method contains important things to handle the position of the element.
		super.onTick(item);
		
		//Applying/Syncing the cached isRedColor property variable to the actual element.
		//This will also reset the element's value if it's not customized by a layout anymore.
		((ExampleCustomVanillaElement)this.element).isRedColor = this.isRedColor;
		
	}

	@Override
	public Map<String, String> getProperties() {
		
		Map<String, String> m = new HashMap<String, String>();
		
		//It's really important to only save customized variables (variables that don't have the default value),
		//otherwise they could override real customizations.
		if (this.isRedColor) {
			m.put("redcolor", "true");
		}
		
		return m;
		
	}

}
```
</details>

### Adding the Element

The last step is to add your `HudElementContainer` to the mod by using the `de.keksuccino.fancyhud.api.hud.HudElementRegistry`.

Same as for registering a `CustomizationItemContainer`, this should be done via Konkrete's PostLoadingEvent system, because registering elements too early can cause problems.

<details>
<summary><b>CLICK TO EXPAND EXAMPLE CODE</b></summary>

```java
//Constructor of your mod's main class
public ExampleMod() {

    Konkrete.addPostLoadingEvent("examplemodid", this::onClientSetup);

}

//Method with everything you want to load and initialize in the post mod loading phase
private void onClientSetup() {

    //Here you're registering your element container to the HudElementRegistry
    HudElementRegistry.getInstance().register(new ExampleCustomVanillaElementContainer());

}
```
</details>

This element will now be part of the HUD by default and can be customized in the editor!

## Getting Values of Vanilla Elements

You can get values like the current position, size and other things from vanilla elements.

This is useful when your mod is overriding a vanilla element, like the health bar.<br>
Overridden elements will no longer be customizable by FancyHud, that's why you may want to add support for it on your own.

That way, you can, for example, sync the current position of the overridden element with your custom one.<br>
Then the position of your custom element will change when the end-user changes the position of the vanilla element.

You can get all vanilla HUD elements by using `de.keksuccino.fancyhud.api.IngameHud`.

```java
//Will get the currently active GUI instance (there are different ones for the editor and the real HUD)
IngameHud.getInstance().getGui();
			
//This, for example, will get the current position of the armor bar
int i = IngameHud.getInstance().getArmorBar().x;
			
//This will get a property value of the crosshair
boolean b = IngameHud.getInstance().getCrosshair().invertCrosshairColors;
```
