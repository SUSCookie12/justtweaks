# Just Tweaks

A multi-loader Minecraft mod (Fabric / Forge / NeoForge) targeting **Minecraft 26.1.2** with a collection of small quality-of-life tweaks.

---

## Features

1. ### 🌾 Right-Click Harvest & Auto-Replant
   - **Right-click** fully-grown crops (wheat, carrots, potatoes, beetroot, nether wart) to harvest
   - Automatically **replants** a seed from the player's inventory or the crop's own drop
   - Works for all crop types

2. ### 💨 Air Bottle
   - **Right-click** with an empty Glass Bottle (above water) → fills with air → **Air Bottle** (plays fill sound)
   - **Right-click** Air Bottle **underwater** → refills **3-5 air bubbles** + returns Glass Bottle
   - **Right-click** Air Bottle **above water** → empties back to Glass Bottle
   - Stacks to 16

3. ### 🚗 Instant Vehicle Pickup
   - **Sneak + right-click** any boat or minecart → instantly breaks and picks it up
   - Works for all variants (chest boats, chest/hopper/furnace minecarts, etc.)
   - No more punching boats in water or chasing drifting minecarts

4. ### 🚪 Double Doors
   - Opening one door **automatically opens the adjacent matching door** of the same type
   - Works for all door types (oak, iron, spruce, etc.)
   - Both doors open/close together

5. ### 🛤️ Chained Minecarts + Faster Speed
   - **Shift + right-click** Minecart A → selects it; **shift + right-click** Minecart B → links them with a visible chain line
   - **Repeat** on the same cart → deselects
   - **Chain physics**: linked carts stay within ~2.5–3 blocks of each other (rope-like pulling force)
   - **Unbreakable**: chains never break from distance
   - **Max 12** minecarts in a single chain
   - **Faster movement**: maximum speed increased to **~10 b/s** with gradual acceleration over ~5 seconds
   - Chain rendering uses lead-style line between linked carts; pull disabled when riding

6. ### ⛏️ Full Tree Mining
   - Hold the **Full Tree Mining key** (bindable in Controls → Just Tweaks) and break a bottom log
   - Queued logs break **1/tick** with 1 durability charge per log (respects tool enchantments)
   - After all logs are broken, **leaves accelerate** — only leaves with no adjacent logs (other trees) are destroyed
   - Small or non-structural trees are ignored

7. ### ⛏️ Vein Mining
   - Hold the **Vein Mining key** (bindable in Controls → Just Tweaks) and break an ore block
   - **Ores**: all connected ores break 1/tick (max 200 blocks), drops consolidate at origin
   - **Sand, Gravel, Clay**: break instantly (max 32 blocks, Chebyshev distance ≤ 4), client-only updates prevent falling physics
   - 1 durability charge per block; respects **Silk Touch**, **Fortune**, and all tool enchantments

8. ### 🕯️ Glow Torch
   - Crafted from **1 Glow Ink Sac + 1 Stick** → **6 Glow Torches**
   - Emits blue **Soul Fire** particles instead of yellow flame
   - **Waterloggable** — can be placed underwater; water flows into the block instead of breaking it
   - **Placement**: works on walls and floors
   - Light level: 15

9. ### 🔨 Remove Anvil "Too Expensive!" Cap
   - Anvils no longer lock up at 40 levels — repair and combine infinitely
   - XP cost still increases with each repair; no hard cap
   - Keep your favorite gear forever

10. ### 🐴 Craftable Horse Armor
    - Craft **Iron**, **Gold**, **Diamond**, **Copper**, and **Netherite** horse armor (7 ingots/gems, chestplate shape)
    - Leather horse armor already craftable in vanilla

11. ### 💡 Dynamic Light System
    - **Light Source** curio/trinket slot (hand slot)
    - Place any light-emitting item (torch, glowstone, etc.) in the slot for **dynamic player-following light**
    - Light updates every tick with section recompilation (r=1, 27 sections)

12. ### 🔔 Durability Warning
    - Flashes the screen **red** and plays a sound when a tool reaches critical durability
    - Works for all tools and weapons

13. ### 📖 All Recipes Unlocked
    - All crafting recipes are automatically unlocked on login
    - No need to collect recipe books or interact with crafting stations

14. ### 🏹 True Infinity Bows
    - Bows with **Infinity** enchantment no longer require an arrow in your inventory
    - Shoot freely even with an empty inventory

15. ### 🔥 Cozy Campfire Healing
    - Standing within **5 blocks** of a lit campfire grants **Regeneration I**
    - Heals 1 HP every 2 seconds while you stay near the fire
    - Works for all campfire types (normal, soul)

16. ### 🛡️ Feather Falling Protects Farmland
    - Boots with **Feather Falling** prevent farmland from being trampled into dirt
    - Jump on your crops worry-free

17. ### 🧍 Armor Stand Pose-ability
    - **Sneak + right-click** an armor stand to cycle through poses (salute, arms-folded, waving)
    - Inspired by Bedrock Edition armor stand system

18. ### 💎 No-Burn Netherite
    - Netherite items are immune to cactus destruction
    - Fireproof + cactus-proof



### 👁️ Enderman Anti-Griefing
- Endermen can no longer pick up blocks from the world
- Keeps your terrain intact without disabling mob griefing entirely

---

## Setup

### Requirements
- Minecraft **26.1.2**
- Java **25**
- Gradle **9.5.1**

### Build
```bash
.\gradlew.bat build              # Build all loaders
.\gradlew.bat :fabric:build      # Build Fabric only
.\gradlew.bat :forge:build       # Build Forge only
.\gradlew.bat :neoforge:build    # Build NeoForge only
```

### Run
```bash
.\gradlew.bat :fabric:runClient
.\gradlew.bat :forge:runClient
.\gradlew.bat :neoforge:runClient
```

---

## Project Structure
```
├── common/          Shared code (blocks, items, entities, mixin interfaces)
├── fabric/          Fabric loader entrypoint + fabric.mod.json
├── forge/           Forge loader entrypoint + mods.toml
├── neoforge/        NeoForge loader entrypoint + neoforge.mods.toml
├── build.gradle     Root config (Java 25, repos, subproject config)
├── settings.gradle  Multi-project + plugin management
└── gradle.properties  Version pins
```

## Technical Notes
- Uses Mojang official mappings (unobfuscated in 26.1.2)
- Mixins are in the Fabric module only (common has `compileOnly` Minecraft)
- Block registration requires `.setId(ResourceKey)` on properties (26.1.2 API change)
- Item models require a file in both `models/item/` and `items/` (26.1.2 item system)

- Chain rendering uses `WeakHashMap<MinecartRenderState, List<double[]>>` to pass data from `extractRenderState()` to `submit()`
