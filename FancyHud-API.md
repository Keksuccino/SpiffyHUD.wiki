## About

FancyHud contains some neat little tools for modders!<br>
The API allows you to add your own dynamic (session-specific) text values, new HUD elements and even vanilla-like HUD elements that will be part of every HUD by default.

> **NOTE**: To use the API, you need to add FancyHud as library to your classpath.<br>
You can download a deobfuscated (dev) version from CurseForge. [SOON - NOT AVAILABLE ATM]

## Custom Dynamic Text Values
Dynamic text values, aka. session-specific values, are placeholders you can put into text elements.<br>
These placeholders get replaced with real values later, so it's possible to add, for example, a text element that always shows the current player health.

FancyHud already contains a lot of default values, but there's always more you can do with it, right?

That's why FH has API tools to easily add your own dynamic text values via your own mod.

### Adding Values
To add a new value to the mod, you need to register it to the `de.keksuccino.fancyhud.api.DynamicValueRegistry`.

> **NOTE**: It doesn't really matter at what point you register values, but try to only register them at mod init.

The two example values added in the code below will both show the current millisecond system time later.<br>
The value gets updated every tick.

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
        return "MS" + System.currentTimeMillis();

    });

    //Registering another value.
    r.registerValue("anotherid", "Another Cool Value", valueCategory, (v) -> {

        return "BETTER_MS" + System.currentTimeMillis();

    });

}
```