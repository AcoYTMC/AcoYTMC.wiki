AcornLib is a library is use in almost every single one of my mods, and is used by a few other modders!

## Features!
AcornLib features an extensive API! While there are a few minecraft-version-specific features, many of them are universal in supported versions!
> (Something to note: "actively supported versions," are just versions I commonly mod for [1.21.1 and 1.21.11]).

## Implementation Guide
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

    // Config
    modApi ("com.terraformersmc:modmenu:${project.modmenu_version}")
    modImplementation ("maven.modrinth:midnightlib:${project.midnightlib_version}")

    /// ONLY IF 1.21.1
    // Trinkets
    modCompileOnly "dev.emi:trinkets:${project.trinkets_version}"

    // MixinSquared
    include(implementation(annotationProcessor("com.github.bawnorton.mixinsquared:mixinsquared-fabric:${project.mixinsquared_version}")))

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
(According Versions can be found [here]())