# Modern Combat 1.8.9

Production-ready Minecraft Forge **1.8.9** mod that brings modern combat (Mace + Spear) and the **26.2 resource pack** visual layer while remaining **100% compatible with OptiFine 1.8.9 HD U M5**.

## Features

### Visual Layer
- Embeds the supplied **26.2.x-Template** resource pack.
- Injected as a primary `IResourcePack` at client pre-init so the game looks modern out of the box.
- User resource packs still take priority when placed higher in the list.
- **No Mixins** on `RenderGlobal`, `EntityRenderer`, `ItemRenderer` or `BlockModelRenderer`.

### Mace (`moderncombat:mace`)
- High durability (500), repairable with iron or blaze rod.
- **Smash Attack**: fall > 1.5 blocks then hit → cancel fall damage + scaled bonus damage:
  - 0–3 blocks: +4.0 / block
  - 3–8 blocks: +2.0 / block
  - 8+: +1.0 / block
- **Density I–V**: +0.5 damage per block fallen per level
- **Breach I–IV**: reduces armor effectiveness (~15 % per level)
- **Wind Burst I–III**: launches the player upward after a successful smash (chainable)
- AoE knockback shockwave + anvil/crit particles

### Spear (Wood / Stone / Iron / Gold / Diamond)
- Extended **4.5-block reach** (server-verified raycast + packet)
- Right-click brace / lunge stance (FOV zoom + thrust animation in first-person)
- Damage scales with horizontal velocity (sprint / mount / fall)
- Crafting recipes included

## Build

```bash
# Requires Java 8 and a working ForgeGradle 2.1 environment
./gradlew setupDecompWorkspace
./gradlew build
```

The resulting jar is in `build/libs/`. Place it in your 1.8.9 `mods` folder together with OptiFine HD U M5.

## Project Layout

```
ModernCombat189/
├── build.gradle
├── gradle.properties
├── src/main/java/com/moderncombat/
│   ├── ModernCombat.java
│   ├── client/          (ResourcePackInjector, ClientEvents)
│   ├── common/          (CommonEvents – smash, fall, velocity)
│   ├── enchant/         (Density, Breach, WindBurst)
│   ├── item/            (ItemMace, ItemSpear, ModItems)
│   ├── network/         (PacketHandler, PacketMaceSmash, PacketSpearReach)
│   └── proxy/           (ClientProxy, CommonProxy)
└── src/main/resources/
    ├── 26.2.x-Template.zip          ← primary visual pack
    ├── mcmod.info
    ├── META-INF/moderncombat_at.cfg
    └── assets/moderncombat/
        ├── lang/en_US.lang
        ├── models/item/*.json
        └── textures/items/*.png
```

## Notes on 26.2 Assets
Modern 1.21-style models/blockstates are **not** fully loadable by the 1.8.9 renderer. The injected pack supplies textures and any assets whose paths match 1.8.9 expectations. Full model conversion would require a separate asset pipeline. The combat systems work independently of the pack.

## Compatibility
- Forge 1.8.9-11.15.1.2318
- OptiFine 1.8.9 HD U M5 (shaders, CIT, dynamic lights)
- No core-mod or destructive Mixins
