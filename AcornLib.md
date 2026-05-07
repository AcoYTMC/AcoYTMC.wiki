AcornLib is a library is use in almost every single one of my mods, and is used by a few other modders!

# Features!
AcornLib features an extensive API! While there are a few minecraft-version-specific features, many of them are universal in supported versions!
> (Something to note: "actively supported versions," are just versions I commonly mod for [1.21.1 and 1.21.11]).

## Client
- `RangedSoundInstance` (Credit [BouncingElf10](https://github.com/BouncingElf10/))
  - Allows you to play a sound at a location, which can only be heard by players within a certain range.
- `Alignments`
  - Allows you to align a texture to part of the player's screen, examples in the `AlignmentRenderTest` class.
- `Easings` (Credit [eeverest](https://github.com/eeverestt))
  - All the easings from [easings.dev](https://www.easings.dev/).

## Effect
- `UnclearableEffect`
  - A status effect that can only be cleared by commands.

## Event
- `BetterItemTooltipEvent`
  - A version of `ItemTooltipEvent` that appends before attributes and lore.
- `CanConsumeItemEvent`
  - Disallows players from eating specified items.
- `CanEntityHealEvent`
  - Disallows players from healing.
- `CustomRiptideEvent`
  - Allows you to specify a custom riptide texture to use.
- `FilterRecipesEvent`
  - Allows you to filter recipes on datapack load.
- `RenderOverlayEvent`
  - Allows you to render an overlay, although this is completely useless since `HudElement` and `HudRenderCallback` exist.

## Item
- `AcornItemSettings`
  - Allows you to add AcornLib components to any item the same way one would use default `Item.Settings` (or `Item.Properties` in mojmaps).
- `AdvancedBlockingItem`
  - Allows you to specify whether or not a player may block damage.
- `AdvBurningItem`
  - Allows you to apply burn time to entities before damaging, allowing for cooked food on mob kill.
- `ArmPosableItem`
  - Allows you to pose the player holding said item's arms. In 1.21.11 `entity` is replaced with a `BipedEntityRenderState`.
- `CritEffectItem`
  - Allows you to run code on "crit" with an item.
- `CustomHitParticleItem`
  - Allows you to spawn particles post-attack.
- `CustomHitSoundItem`
  - Allows you to play a sound post-attack.
- `CustomKillSourceItem`
  - Allows you to modify the provided `DamageSource` based on the entity the damage is being applied to.
- `ItemWithSkins`
  - Allows you to give items skins via AcornLib's `SKIN` component. All it really does is reset the skin if the player is not a supporter. It also allows overriding the `isSupporter` method. Defaults to being an AcoYT supporter.
- `KillEffectItem`
  - Allows you to run code after killing an entity.
- `KillEffectNoDieItem`
  - Allows you to run code after killing an entity, returns whether or not to keep said entity alive. You must also change the entity's current health in order to do this correctly.
- `ModelVaryingItem`
  - (**IN 1.21.1**) Allows you to change what `Identifier` model is being used when rendering the current item. Extends `LayeredModelItem`.
  - (**IN 1.21.11**) Allows you to change what item state is being used when rendering the current item.
- `ShieldBreaker`
  - Allows you to set a time for how long to disable the victim's shield if they're hit while blocking.
- `SprintUsableItem`
  - Extending this does the same thing as setting `UseEffectsComponent.canSprint` to true in 1.21.11.
- `SupporterFeaturesItem`
  - Allows you to get and set the `SKIN` of the current `ItemStack`.

## Registrant
Registrants allow you to register objects, and register lang for all registered objects. There are currently registrants for: `EntityAttribute`, `BlockEntityType`, `Block`, `ComponentType`, `EntityType`, `Fluid`, `ItemGroup`, `Item`, `ParticleType`, `Potion`, `ScreenHandlerType`, `SoundEvent`, and `StatusEffect`. `RegistrantBase` can also be implemented for custom registries. An example would look like so:
```java
public class TestRegistrant extends RegistrantBase<Test> {
    public TestRegistrant(String modId) {
        super(modId, TestRegistries.TEST);
    }

    public void registerLang(RegistryWrapper.WrapperLookup registries, FabricLanguageProvider.TranslationBuilder builder) {
        this.toRegister.forEach(test-> {
            Identifier id = getId(test);
            builder.add(Util.createTranslationKey("test", id), formatString(id.getPath()));
        });
    }
}
```

## Templates
There are a few template classes you can implement in your mod!

- `CompatMixinPlugin`
  - Allows mixins in the `mixin.compat.` package to only load if the specified modId is loaded. An example being a mixin in `com.test.test_mod.mixin.compat.modmenu.TestMixin` would only be loaded if `modmenu` is loaded. This however, does not support mod identifiers with dashes.
- `LoadShadersEvent`
  - Allows you to load a shader pack with Iris if the client player is inside a specified world.
- `StatusEffectBase`
  - Just a simple base that allows you to instantiate `StatusEffect` constructors.

## Util
- `DataUtils`
  - Allows you to register lang for damage types, potions, enchantments (with and without descriptions), and MidnightLib configs.
  - Allows you to register an item state file (`items/`) when an `ItemModelGenerator` and item is supplied.
  - Allows you to get an item's translation key with a suffix.
- `ItemUtils`
  - Allows you to modify a single item, or a list of item's name color with a decimal code or `String` hex code.
  - Allows you to check if a stack has an enchantment via a `String` identifier.
  - Allows you to apply an enchantment to and `ItemStack`.
  - Allows you to get the level of a specified enchantment on an `ItemStack`.
  - Allows you to apply a component to all items.
  - Allows you to get all non-empty `ItemStack`s held by a `LivingEntity`.
- `MiscUtils`
  - Allows you to play a sound for all entities in a range.
  - Allows you to check if an entity is looking down.
  - Allows you to check if an `ItemDisplayContext` is a GUI variant.
  - Allows you to run a `Runnable` if a development environment.
  - Allows you to run a `Runnable` if a specified mod is loaded (an `if` statement should usually be used instead`).
  - Allows you to check if a specified resource pack is enabled.
  - Allows you to check if the current language is the specified language code.
  - Allows you to format a `String` (eg. turns "test_item" into "Test Item").
  - Allows you to camel case a `String` (eg. turns "test_item" into "testItem").
  - Allows you to get the contents of a `String` after a specified `char`.
  - Allows you to get the current tick delta.
- `NetworkingUtils`
  - Allows you to send a payload to all players on a server if a `MinecraftServer` or `ServerWorld` is provided. Also allows you to filter players.
- `ParticleUtils`
  - Allows you to spawn sweep particles in front of the specified `PlayerEntity`.

# Implementation Guide
In order to implement AcornLib in your project, you need to do as follows:
- In your `build.gradle`, replace your `repositories` block with this, or input the repositories listed here into your block.
```gradle
repositories {
    // Modrinth
    exclusiveContent {
        forRepository {
            maven {
                name = "Modrinth"
                url = "https://api.modrinth.com/maven"
            }
        }
        filter {
            includeGroup "maven.modrinth"
        }
    }

    // Mod Menu
    maven {
        name = "Terraformers"
        url = "https://maven.terraformersmc.com/"
    }

    // MixinSquared
    maven { url "https://maven.bawnorton.com/releases" }

    // CCA
    maven {
        name = "Ladysnake Mods"
        url = 'https://maven.ladysnake.org/releases'
    }
}
```
- In your `build.gradle`, replace your `dependencies` block with this, or input the dependencies listed here into your block.
```gradle
dependencies {
    // AcornLib
    modImplementation "maven.modrinth:acornlib:${project.acornlib_version}"

    // MixinSquared
    include(implementation(annotationProcessor("com.github.bawnorton.mixinsquared:mixinsquared-fabric:${project.mixinsquared_version}")))

    // Config
    modApi ("com.terraformersmc:modmenu:${project.modmenu_version}")
    modImplementation ("maven.modrinth:midnightlib:${project.midnightlib_version}")

    /// ONLY IF 1.21.1
    // Trinkets
    modImplementation "dev.emi:trinkets:${project.trinkets_version}"

    // CCA
    modImplementation include("org.ladysnake.cardinal-components-api:cardinal-components-base:${project.cca_version}")
    modImplementation include("org.ladysnake.cardinal-components-api:cardinal-components-entity:${project.cca_version}")
}
```
- Add these into your `gradle.properties` file.
```gradle
acornlib_version=VERSION

mixinsquared_version=0.3.3

modmenu_version=ACCORDING_MODMENU_VERSION
midnightlib_version=ACCORDING_MIDNIGHTLIB_VERSION

cca_version=ACCORDING_CCA_VERSION
```
(According Versions can be found [here](https://github.com/AcoYTMC/AcoYTMC/wiki/AcornLib#according-versions))

## According Versions
### Version Order `Minecraft`, `ModMenu`, `MidnightLib`, `CCA`
- `26.1`, `18.0.0-alpha.6`, `1.9.2+26.1-fabric`, `8.0.0-alpha.4+26.1-rc-2`
- `1.21.11`, `17.0.0`, `1.9.2+1.21.11-fabric`, `7.3.1`
- `1.21.5`, `14.0.0-rc.2`, `1.7.3+1.21.4-fabric`, `NONE`
- `1.21.1`, `11.0.3`, `1.7.5+1.21.1-fabric`, `6.1.1`