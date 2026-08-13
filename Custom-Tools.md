Just like Custom Blocks, Custom Tools are based on a CustomToolType. A CustomToolType controls the behaviour and looks of its Tools. This page will only cover the basics and some concepts. For more information on a specific topic or method, please refer to the [Javadocs]().

## Basics
CustomToolTypes require at minimum a display name, a base material for the itemstack, a mining speed and, if the base material is not damageable, a maximum durability. If base material is damageable, its maximum durability will be used if none is set.<br>
Configurable options of a CustomToolType are:
- Display Name
- Lore
- Mining Speed (not vanilla-bound, for base values refer to the [Minecraft Wiki](https://minecraft.wiki/w/Breaking#Mining_efficiency)
- Mining Level (not vanilla-bound, for base values refer to the [Minecraft Wiki](https://minecraft.wiki/w/Tiers#Mining_level)
- Maximum Durability (not vanilla-bound)
- Affected by Wrong Tool
- Affected by Underwater
- Affected by Floating

## Creating and Registering a CustomToolType
As previously mentioned, a CustomToolType has many configurations. For this example we will create a Wooden Pickaxe which behaves like a Diamond Pickaxe.
```java
CustomToolType WOOD_DIA_PICKAXE = CustomToolType.builder()
        .name(Component.text("Wooden Diamond Pickaxe"))
        .material(Material.WOODEN_PICKAXE)
        .speed(CustomToolType.MiningSpeed.DIAMOND) // Like with Custom Blocks, this can also just be a decimal value
        .build();
```

### Easy Access
Just like with CustomBlockTypes, CustomToolTypes also need to be registered. We will create a `CustomTools` class including a similar register helper method.
```java
public class CustomTools {
    private static CustomToolType register(Key key, CustomToolType.Builder builder) {
        CustomToolType type = builder.build();
        BuiltinRegistries.TOOL_TYPE.register(key, type);
        return type;
    }
}
```
Now we can easily register our CustomToolType.
```java
public static final CustomToolType WOOD_DIA_PICKAXE = register(
        Key.key("test:wood_dia_pickaxe"),
        CustomToolType.builder()
            .name(Component.text("Wooden Diamond Pickaxe"))
            .material(Material.WOODEN_PICKAXE)
            .speed(CustomToolType.MiningSpeed.DIAMOND)
);
```

## Obtaining the Itemstack
Now that we have successfully created and registered our CustomToolType, we can obtain its representing itemstack. Itemstacks are cached to prevent unneeded recreation.
```java
CustomTool tool = CustomTool.of(CustomTools.WOOD_DIA_PICKAXE);
ItemStack item = tool.itemStack();
```
We can now give the itemstack to ourselves and test our CustomTool.<br>
*insert GIF*