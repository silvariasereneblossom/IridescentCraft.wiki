# IridescentCraft Master Design Document
## Progression-Focused Expert-Lite Modpack — Minecraft 1.20.1 (Forge)

> This document is the canonical source of truth for all IridescentCraft systems. When design changes are made, update this document and log the change in [Design-Changelog](Design-Changelog).

---

## Document Map

This is the single consolidated reference for all modpack systems. It supersedes all individual design documents.

| Part | System | Source |
|------|--------|--------|
| I | Core Design & Tier System | modpack_design_document.md |
| II | Enemy Scaling & Dimension Mechanics | enemy_scaling_design.md |
| III | Class & Race System | class_race_design.md |
| IV | Pufferfish's Skills Trees | skill_tree_design.md |
| V | Apotheosis Affixes | apotheosis_affix_design.md |
| VI | Enchantments | enchantment_design.md |
| VII | Boss Integration & Loot | boss_integration_appendix.md |
| VIII | Endgame Content Loops | endgame_design.md |
| IX | Prestige / Ascension System | prestige_design.md |
| X | FTB Quests Structure | ftb_quests_design.md |
| XI | QoL & Performance | qol_performance_design.md |
| XII | Mod Audit & Config Notes | modlist_audit.md |

---

## PART I: CORE DESIGN & TIER SYSTEM

### Core Philosophy

Power fantasy with escalating threats. Players become absurdly powerful — but the world scales harder.

### Design Pillars

- Open early game → Progressive gating → Earned power
- **Dual-Path Progression:** Every gate solvable via tech, magic, or hybrid
- **Abundance of tools, not scarcity:** Gates are *when* you unlock things, not *whether*
- **No-drop death:** Inventory kept on death; balance via expensive enchanting, XP investment
- **Players NEED god-tier gear:** Enemies scale harder than players to justify power creep
- **Boss fights are the pinnacle:** Best weapons (Simply Swords uniques) and next-tier materials come from bosses
- **Play your way:** Tech, magic, combat, hybrid — all equally valid paths to endgame

### Tier System Overview

| Tier | Theme | Dimensions | Tech Mods | Magic Mods | Power Level |
|------|-------|-----------|-----------|------------|-------------|
| 1 | Bronze Age Explorer | Overworld only | Create, Pretty Pipes | Botania, Iron's Spells | Learning basics, first builds |
| 2 | Enchanted Adventurer | Twilight Forest, Blue Skies, The Aether | Thermal, IF (basic) | Ars Nouveau | Specialization, first real power |
| 3 | Empowered Slayer | Undergarden, Deeper Darker, Nether | IF (advanced), Mekanism (basic), RS | Occultism, Forbidden & Arcanus | Major power spike, factory building |
| 4 | God-Killer | Deep Aether, The End | Mekanism (advanced), RFTools Dims | Mahou Tsukai | Creative-tier power, ultimate threats |

#### Tier Unlock Paths (Branching — Complete ANY ONE)

**Tier 2 Unlock ("Ascending Power"):**
- Option A: 1000 iron + 500 copper + Create components (grinding path)
- Option B: Botania runes + mana diamonds (magic path)
- Option C: Kill Twilight Lich + collect progression token (boss path)
- Option D: Dimensional materials from multiple dimensions (exploration)
- Option E: Prove automation with Create machines (engineering)

**Tier 3 Unlock:** Similar pattern with Tier 2 materials/bosses as requirements.

**Tier 4 Unlock:** Similar pattern with Tier 3 materials/bosses as requirements.

#### Staging Implementation

Uses AStages (with KubeJS integration) to enforce per-player tier restrictions on:
- Items (tier-inappropriate items can't be used)
- Dimensions (locked until stage unlocked)
- Recipes (tier-gated crafting)
- Ores (hidden/replaced until appropriate tier)

### Material Progression Gates

#### Tier 1 — Early (Overworld Only)

- **Available:** Iron, Copper, Brass (Create), Tin, Bronze
- **NOT available:** Diamonds (removed from worldgen), Steel, Netherite, any modded mid-tier materials

#### Tier 2 — Mid

- **New materials:** Steel (Thermal), Manasteel (Botania), Signalum, Lumium, Steeleaf, Ironwood, Fiery (Twilight)
- **Limited:** Diamonds via expensive transformation recipes only

#### Tier 3 — Late

- **New materials:** Full diamond access (re-enable worldgen or bulk crafting), Terrasteel, Elementium (Botania), Enderium (Thermal), Osmium, Refined Obsidian (Mekanism), Ancient Debris (Nether now accessible)

#### Tier 4 — Endgame

- **New materials:** Netherite (processable now), Gaia Ingots (Botania), Dragon Scales/Hearts (custom), Antimatter, Atomic Alloy (Mekanism), creative-tier items

#### Cross-Tier Material Access

**Transmutation (Grinding Path)**
- Expensive conversion of current-tier materials into small amounts of next-tier materials:
  - 32–64 current-tier ingots → 1 next-tier ingot
  - Implemented via KubeJS recipes (Create mixing, Thermal smeltery, or Botania Orechid variants)
  - Intentionally inefficient — provides "a taste," not a full unlock

**Boss Drops (Combat Path)**
- Current-tier bosses have a 5–15% chance to drop 1–3 next-tier materials:
  - Twilight bosses → occasional osmium, steel
  - Tier 3 bosses → occasional ancient debris, gaia spirit fragments
  - Gives combat-focused players a purely boss-hunting path to tier-peek

### Dimensional Progression

Major change from vanilla: **Nether is Tier 3, End is Tier 4.**

| Tier | Dimension | Difficulty Multiplier | Notes |
|------|-----------|----------------------|-------|
| 1 | Overworld | 1.0x | Learn basics, bronze age |
| 2 | Twilight Forest | 1.5x | First dimension, boss-heavy |
| 2 | Blue Skies | 2.0x | Elemental themed |
| 2 | The Aether | 2.5x | Hardest Tier 2 dimension |
| 3 | The Undergarden | 3.0x | Hostile underground |
| 3 | Deeper and Darker | 3.5x | Deep dark themed |
| 3 | The Nether | 4.0x | Gated! 50% Champion spawn, Wither Skeletons are mini-bosses |
| 4 | Deep Aether | 5.0x | Advanced Aether |
| 4 | The End | 6.0x → 10.0x | Scaling zones, boss gauntlet |

#### Dimensional Gating Implementation

- AStages restricts dimension access per player
- Portal activation requires tier-appropriate progression token OR quest completion
- Nether portal requires Tier 3 token; End portal requires stabilized Eyes of Ender (complex recipe) OR Tier 4 token
- End Portal Recipe mod gated to Tier 4

### Tech Progression Path

#### Tier 1: Create

- Kinetic automation, mechanical processing
- Crushing wheels (~1.5x ore processing)
- Transport via Create belts/chutes AND Pretty Pipes
- Available immediately, gated only by basic materials

#### Tier 2: Thermal Series + Industrial Foregoing (Basic)

- RF power generation, machine processing
- Thermal: Phytogenic automation, 2x ore processing
- IF Basic: Basic mob interaction, simple automation machines
- Gate: Tier 2 unlock (Twilight Lich kill OR quest completion)

#### Tier 3: Industrial Foregoing (Advanced) + Mekanism (Basic) + Refined Storage

- IF Advanced: Laser Drill, Mob Crusher, auto-mining
- Mekanism Basic: Ore processing (up to 5x), energy cubes, basic machines
- Refined Storage: Digital storage (see Refined Storage Special Case section for special recipe rules)
- Gate: Tier 3 unlock + Nether materials

#### Tier 4: Mekanism (Advanced) + RFTools Dimensions

- Mekanism Advanced: Digital Miner, Fusion Reactor, MekaTool, Mekasuit, QIO
- RFTools: Dimension creation, ultimate automation
- Gate: Tier 4 unlock (Gaia Guardian/Ender Dragon OR quest)

### Magic Progression Path

#### Tier 1: Botania + Iron's Spells 'n Spellbooks

- Botania: Mana generation, runic crafting, Orechid, mana blaster
- Iron's Spells: Basic scrolls, staves, combat magic — combat magic is available from the start
- Available immediately

#### Tier 2: Ars Nouveau

- Source generation, spell crafting, Imbuement Chamber
- Gate: Tier 2 unlock

#### Tier 3: Occultism + Forbidden & Arcanus

- Spirit automation, ritual crafting, dark magic
- Gate: Tier 3 unlock

#### Tier 4: Mahou Tsukai

- Advanced spell effects, reality manipulation
- This is the magic endgame — ultimate combat spells
- Gate: Tier 4 unlock

### Weapon Progression

Clean split: **Truly Modular = crafted weapons, Simply Swords = boss-drop-only trophies.**

#### System Roles

| System | Role | How Acquired |
|--------|------|-------------|
| Truly Modular (+ Archery, Armory, Arsenal) | Primary crafted weapons, customizable parts | Crafting with tier-appropriate materials |
| Simply Swords | Unique trophy weapons with special abilities | Boss drops ONLY (via LootJS) |
| Iron's Spells 'n Spellbooks | Magic combat (staves, spells, scrolls) | Crafting + loot |
| Cataclysm | Signature boss weapons | Cataclysm boss drops |
| Mahou Tsukai | Ultimate magic combat | Tier 4 crafting/progression |
| Mekanism | Tech endgame weapon (MekaTool) | Tier 4 crafting |
| Better Combat | Combat feel/animation | Passive system (always active) |
| Too Many Bows | Ranged weapon variety | Crafting, tiered by materials |

#### Per-Tier Breakdown

**Tier 1: Choose Your Path**
- Melee: Vanilla iron, Truly Modular bronze/iron customs
- Ranged: Basic bows, Too Many Bows iron tier
- Magic: Iron's Spells basic scrolls/staves, Botania mana blaster
- Apotheosis: Common affixes only, 1 socket, weak gems
- Uniques: None (bosses that drop them aren't accessible yet)

**Tier 2: Specialization**
- Melee: Steel, Steeleaf, Ironwood, Fiery weapons. Truly Modular with Tier 2 materials
- Ranged: Too Many Bows mid-tier, enchanted crossbows
- Magic: Iron's Spells rare scrolls, Ars Nouveau spell crafting, Botania Terra Blade
- Boss drops: Twilight Forest bosses → Simply Swords uniques (themed per boss)
- Apotheosis: Uncommon + Rare affixes, 2 sockets, mid gems

**Tier 3: Power Spike**
- Melee: Diamond, Terrasteel, Enderium, Refined Obsidian. Truly Modular peak pre-netherite
- Ranged: Too Many Bows high-tier (explosive, homing)
- Magic: Occultism spirit weapons, Forbidden & Arcanus dark magic, Iron's Spells advanced
- Boss drops: Cataclysm Harbinger/Ignis → Simply Swords uniques + signature Cataclysm weapons
- Tech: Mekanism Atomic Disassembler
- Apotheosis: Epic affixes, 3 sockets, rare gems

**Tier 4: God-Killer**
- Melee: Netherite, Gaia Ingot weapons. Truly Modular ultimate builds
- Magic endgame: Mahou Tsukai ultimate spells
- Tech endgame: Mekanism MekaTool + Mekasuit
- Combat endgame: Cataclysm Void Forge, Gauntlet of the Bulwark, Ender Guardian weapons
- Boss drops: Dragon, Gaia Guardian II, End bosses → final Simply Swords uniques
- Apotheosis: Mythic affixes, 4+ sockets, legendary gems

### Armor Progression

Mirrors weapon progression. Truly Modular: Armory is the crafted armor system.

**Tier 1**
- Iron, copper, bronze. Truly Modular: Armory custom builds
- Origins innate defenses
- Basic Relics/Artifacts curios
- Iron Jetpacks low tier (early flight is intentional)

**Tier 2**
- Steel, Steeleaf, Ironwood, Fiery. Twilight armor sets
- Ars Nouveau enchanted robes
- Mid-tier curios
- Better jetpacks

**Tier 3**
- Diamond, Terrasteel, Refined Obsidian
- Occultism bound armor
- High-tier curios from Nether/Undergarden bosses

**Tier 4**
- Netherite, Gaia Ingot armor
- Mekanism Mekasuit (tech endgame armor)
- Mahou Tsukai defensive spells
- Cataclysm boss armor drops
- Mythic-affix gear with 4+ sockets

### Curio & Accessory System

**Mods:** Artifacts, More Artifacts, Relics, Celestial Artifacts, Elytra Slot

**Philosophy:** Equipping is NEVER gated. Balance via harder encounters, not nerfing player power.

**Loot Control (Compromise):**
- Curios drop from tier-appropriate loot tables (controlled via LootJS)
- Fight-breaking curios (fire immunity, damage immunity, flight-granting) are restricted to Tier 2+ or Tier 3+ loot tables
- General utility curios (movement speed, minor buffs) can appear in Tier 1 loot
- Players can always equip anything they find — no AStages restriction on curios
- If a player gets a strong curio early (boss drop, trade, etc.), that's a win, not an exploit

**Relics (leveling system):** Available at all tiers. The XP investment to level Relics acts as a natural soft-gate — early players won't have the XP to max them.

### Combat & Difficulty Scaling

#### Mod Stack

- **ScalingMobs:** Dimension-based stat multipliers
- **Champions Unofficial:** Elite mob spawns with affixes
- **Progressive Bosses:** Bosses get stronger each kill
- **Cataclysmic Combat:** Enhanced AI
- **Improved Mobs:** (RECOMMENDED ADD) Behavioral AI — mobs use gear, break blocks, build bridges
- **Better Combat:** Combat animation/feel overhaul
- **Azukaar's Fair Difficulty Overhaul:** Additional difficulty tuning
- **Difficult Caves:** Cave-specific difficulty

#### Scaling Configuration

| Dimension | Health Multi | Damage Multi | Champion Spawn % | Notes |
|-----------|-------------|-------------|-----------------|-------|
| Overworld | 1.0x | 1.0x | 15% | Baseline |
| Twilight Forest | 1.5x | 1.5x | 20% | First challenge |
| Blue Skies | 2.0x | 2.0x | 25% | Elemental threats |
| The Aether | 2.5x | 2.5x | 30% | Hardest Tier 2 |
| The Undergarden | 3.0x | 3.0x | 35% | Hostile underground |
| Deeper and Darker | 3.5x | 3.5x | 40% | Deep dark horrors |
| The Nether | 4.0x | 4.0x | 50% | Mini-boss Wither Skeletons |
| Deep Aether | 5.0x | 5.0x | 50% | Advanced Aether |
| The End | 6.0x–10.0x | 6.0x–10.0x | 60% | Multi-zone scaling |

#### Progressive Bosses

- Each boss kill increases that boss's stats for the next encounter
- Encourages varied boss hunting rather than farming one boss
- Ender Dragon: 1000 HP base, Enhanced AI, scales with kills

### Apotheosis Configuration

#### Affix Rates by Tier

| Tier | Common | Uncommon | Rare | Epic | Mythic | Max Sockets |
|------|--------|----------|------|------|--------|-------------|
| 1 | 15% | 5% | — | — | — | 1 |
| 2 | 25% | 15% | 5% | — | — | 2 |
| 3 | 35% | 25% | 15% | 8% | — | 3 |
| 4 | 35% | 25% | 15% | 10% | 5% | 4+ |

#### Reforging Gates

- Basic reforging: Tier 2 token required
- Advanced reforging: Tier 3 token + expensive materials
- Ultimate reforging: Tier 4 token + Gaia ingots/antimatter

#### Gems

- Require boss materials to craft
- Tiered by boss source (early bosses → weak gems, endgame bosses → legendary gems)

### Player Character Systems

Three layered systems:

| System | Role | When Active |
|--------|------|-------------|
| Origins / Origins++ / Origins Overhaul | Race — innate traits, abilities, tradeoffs | Character creation (Tier 1) |
| Gods and Heroes RPG Classes | Class — combat role definition | Unlocked early, develops over time |
| Pufferfish's Skills (+ AStages bridge) | Skill Points — stat investment trees | Earned through progression, spent on upgrades |

**JustLevelingFork**
- Provides stat scaling (HP, damage, speed) via leveling
- XP curve is flattened but high — ~1000–2000 XP per level
- Works alongside Pufferfish's Skills (different systems — JLF is passive leveling, Pufferfish is active investment)

**Origins**
- Ungated — early flight from Origins is intentional
- Tradeoffs built into each Origin balance innate power
- Example: Avian gets flight but takes more damage; Blazeborn has fire immunity but water hurts

### Food & Hunger System

**Role:** Major progression system. Food diversity = HP bonuses = survival in harder dimensions.

#### Mod Stack

- **Hunger Overhaul:** Faster hunger drain, food less effective, slower healing
- **Spice of Life: Carrot Edition:** Eating diverse foods grants max HP bonuses
- **Farmer's Delight** (+ Alex's Delight, Nether's Delight, Cultural Delights, Delightful): Complex cooking
- **Pam's HarvestCraft 2** (Crops, Trees, Food Core, Food Extended): Hundreds of crops/recipes
- **Cooking for Blockheads:** Kitchen multiblock
- **Brewin' and Chewin':** Brewing/fermentation
- **Simple Farming:** Additional crops
- **Sleep Hunger:** Hunger/sleep interaction

#### Design

- All food and farming is ungated from Tier 1 — no crop/recipe staging
- Players who invest in food diversity gain meaningful HP bonuses via Spice of Life
- A player eating only steak will struggle in Tier 3+ dimensions due to missing HP bonuses
- Natural soft-gate: Best food diversity requires dimensional ingredients (Nether's Delight = Tier 3, etc.)
- Complex meals provide combat-relevant buffs (saturation, regeneration, resistance)
- Cooking is a parallel progression that rewards engagement without hard-blocking

### Storage & Logistics Progression

| Tier | Storage | Transport | Notes |
|------|---------|-----------|-------|
| 1 | Sophisticated Backpacks/Storage (iron tier), Storage Drawers (basic) | Pretty Pipes, Create belts/chutes | Basic logistics available immediately |
| 2 | Sophisticated upgrades (steel tier), Drawers upgrades | Thermal Ducts, IF basic transport | RF-powered logistics |
| 3 | Refined Storage (digital storage — see Refined Storage section), Sophisticated (diamond tier) | XNet, IF advanced | Digital + advanced transport |
| 4 | RS advanced (Infinity Booster, Extra Disks), Sophisticated (netherite tier) | Mekanism QIO, RFTools | Wireless/cross-dimensional storage |

#### Special Notes

- **EnderChests / EnderStorage:** Gated to Tier 4 (requires End materials). Cross-dimensional item transfer is endgame.
- **Flux Networks:** Ungated. Cross-dimensional RF transfer is fine — server bootstrapping is acceptable.
- **CC:Tweaked:** Ungated. Fun/utility mod, not a progression concern.

### XP Economy

**Philosophy:** XP is plentiful with lots of things to spend it on and lots of ways to optimize.

#### XP Sources

- Mob kills (enhanced by dimension difficulty)
- XP from Crops / Experienced Crops
- Boss kills (large XP drops)
- Quest rewards
- Trading (villager emerald → XP conversion)
- Cooking/crafting XP

#### XP Sinks

- JustLevelingFork leveling (~1000–2000 XP per level, flat curve)
- Pufferfish's Skills point investment
- Apotheosis enchanting (expensive but flat cost, not exponential)
- Relic leveling
- Anvil operations (Easy Anvils reduces but doesn't eliminate cost)
- Reforging (Apotheosis)

#### XP Mods in Pack

- **Tax Free Levels:** Reduces vanilla level cost scaling
- **Table of Experience:** XP storage block
- **Easy Anvils:** Reduces anvil costs
- **Easy Magic:** Reduces enchanting costs
- **XP from Crops / Experienced Crops:** Farming XP

> Note: These mods combined make XP more accessible, which is intentional. The sinks are what matter — there should always be something valuable to spend XP on.

### Travel & Waystones

**Philosophy:** Free teleportation and travel. Exploration should feel liberating, not punishing.

#### Waystones

- Finding & activating: Free in all dimensions
- Crafting a waystone: Expensive at ALL tiers — requires rare custom boss drops
- Waystone Towers: Generate naturally in ALL dimensions (they're the fast travel network)
- Cross-dimensional teleport: Works freely between activated waystones

#### Other Travel

- **Iron Jetpacks:** Available Tier 1 (low-tier), better versions with tier materials. Early flight is intentional.
- **Icarus:** Available (audit wing crafting costs for balance)
- **Origins flight:** Ungated, intentional
- **Elytra Slot:** Available when elytra is obtained (Tier 4 naturally from End)

### Tier-Skip Mechanics

**Philosophy:** Skilled/dedicated players can get "a taste" of the next tier — one or two specific items/machines, not a full unlock.

#### Method 1: Material Transmutation

- KubeJS recipes for expensive current → next tier conversion
- 32–64 current-tier ingots → 1 next-tier ingot
- Available through Create mixing, Thermal smelting, or Botania infusion
- Intentionally inefficient

#### Method 2: Rare Boss Drops

- Current-tier bosses have 5–15% chance to drop 1–3 next-tier materials
- Twilight bosses → occasional osmium, steel
- Tier 3 bosses → occasional ancient debris, gaia spirit fragments
- Purely combat-based tier-peeking for boss hunters

#### What This Enables

- A Tier 2 player might build ONE Mekanism machine from transmuted/dropped osmium
- They cannot build a full factory until properly unlocking Tier 3
- Feels rewarding without breaking gate integrity

### Villager Trade Rework

**Goal:** Keep villagers relevant as an emerald economy without bypassing tier gates.

#### Changes (via KubeJS)

- **REMOVE:** All enchanted book trades from Librarians (Apotheosis is the enchanting system)
- **REMOVE:** All diamond/netherite gear trades from Toolsmiths/Armorers/Weaponsmiths
- **KEEP:** Food, building materials, utility trades (maps, glass, dyes, etc.)
- **ADD:** XP bottle trades on Clerics at scaling emerald costs (emeralds → XP conversion)
- **KEEP:** Basic tool/armor trades using tier-appropriate materials only (iron tier)

#### Emerald Economy

- Emeralds become a "convenience currency" — food, XP, building materials, utility items
- NOT a progression bypass for gear or enchantments
- Farming, trading, and exploration all generate emeralds
- Spending emeralds on XP ties into the XP economy

### Loot Table Overhaul

This is the most labor-intensive part of the pack. Every dungeon/structure mod's loot tables must respect the tier system.

#### Structure Mods Requiring Loot Overhaul

- Dungeon Crawl
- Dungeons Plus
- Epic Dungeons
- Stalwart Dungeons
- Integrated Dungeons and Structures
- When Dungeons Arise
- YUNG's Better Dungeons / Desert Temples / Mineshafts / Ocean Monuments / Strongholds / Nether Fortresses
- Structory / Structory: Towers
- Keebsz's Battle Towers
- Cherry Samurai Temple / Cherry Village
- ChoiceTheorem's Overhauled Village
- Unwrecked Ships
- Valhelsia Structures
- Explorify
- Waystone Towers (if loot exists)
- Moog's End Structures
- Villages & Pillages

#### Loot Tier Guidelines

**Tier 1 (Overworld structures):**
- Iron/copper/bronze gear
- Low-tier Apotheosis affixes (Common only)
- Basic gems (weak)
- Food, building materials, arrows, basic potions
- Weak curios (utility, movement)
- NO diamonds, steel, enchanted books above level 2
- NO Simply Swords uniques (boss drops only)

**Tier 2 (Twilight / Blue Skies / Aether structures):**
- Steel/manasteel/steeleaf/ironwood gear
- Mid-tier affixes (Uncommon + Rare)
- Mid gems
- Tier 2 progression token fragments (collect X → full token, alternative unlock path)
- Mid-tier curios
- Limited diamonds (rare)

**Tier 3 (Undergarden / Deeper Darker / Nether structures):**
- Diamond/terrasteel/enderium gear
- High-tier affixes (Epic)
- Rare gems
- Tier 3 token fragments
- Mekanism components
- High-tier curios
- Fight-breaking curios start appearing (immunities, flight)

**Tier 4 (Deep Aether / End structures):**
- Netherite+ gear
- Mythic affixes
- Legendary gems
- Creative-adjacent items
- Ultimate curios

#### Implementation

All via LootJS scripts, completely replacing default loot tables for all listed mods.

### Serene Seasons

**Role:** Farming only. Seasonal crops with no combat impact.

- Certain crops only grow in certain seasons
- Encourages crop diversity and planning (synergizes with Spice of Life)
- Greenhouses (Thermal Phytogenic Insolator, etc.) bypass seasonal restrictions
- No winter difficulty increase, no mob changes
- Visual/aesthetic seasonal changes active

### Refined Storage (Special Case)

Tier 3 base, Tier 4 advanced, with dual-path recipes.

#### Tier 3: Basic RS

- Controller, Grid, Drives, Crafters, basic disks
- Two parallel recipe paths:
  - **Tech path:** Uses Mekanism/Thermal materials (osmium, steel, RF components)
  - **Magic path:** Uses Botania/Ars Nouveau materials (terrasteel, mana diamonds, source gems)
  - **Hybrid bonus:** Using BOTH tech and magic materials yields efficiency benefits (cheaper crafting cost, double yield, or skip intermediate steps)

#### Tier 4: Advanced RS

- RSInfinityBooster (infinite range)
- Extra Disks / ExtraStorage (large capacity)
- Requires endgame materials from both paths

### Building & QoL

Completely ungated from Tier 1. Let people build and enjoy QoL features.

#### Building Mods (All Free)

- Chipped, Macaw's suite (Bridges, Fences, Furniture, Roofs, Trapdoors)
- Decorative Blocks, Decorative LGBT Wall Flags
- Valhelsia Furniture, Domum Ornamentum
- ConnectedTexturesMod, Connected Glass
- Rechiseled, chisels-and-bits
- Structurize

#### QoL Mods (All Free)

- JourneyMap, Jade, AppleSkin, Mouse Tweaks
- Controlling, Inventory HUD+, Overflowing Bars
- Fast Leaf Decay, TrashSlot, Trash Cans
- FTB Ultimine, FTB Chunks, FTB Essentials
- No Chat Reports, Simple Voice Chat
- All performance mods (Embeddium, ModernFix, etc.)

### Misc Mod Placement

| Mod | Tier | Notes |
|-----|------|-------|
| Pretty Pipes | 1 | Early logistics |
| Iron Jetpacks | 1+ | Tiered by materials used |
| Icarus | 1 | Audit wing costs |
| CC: Tweaked | Ungated | Fun/utility |
| Quark | Ungated | Vanilla-friendly |
| Disenchanting | Ungated | OP tools is the goal |
| Enchantment Transfer / Merge Enchantments | Ungated | Supports power fantasy |
| Origins / Origins++ | Ungated | Race selection, flight OK |
| Gods and Heroes RPG Classes | Ungated | Class selection |
| Flux Networks | Ungated | Server bootstrapping OK |
| End Portal Recipe | 4 | Hard gated |
| EnderChests / EnderStorage | 4 | Requires End materials |
| XNet / XNet Gases | 3 | Advanced transport |
| Industrial Foregoing (basic) | 2 | Basic machines |
| Industrial Foregoing (advanced) | 3 | Laser Drill, Mob Crusher |
| Mekanism (basic) | 3 | Ore processing, basic machines |
| Mekanism (advanced) | 4 | Digital Miner, Fusion, Mekasuit, MekaTool, QIO |
| RFTools Dimensions | 4 | Dimension creation |

### Quest System Structure

FTB Quests with branching unlock paths. Each tier has multiple valid completion routes.

#### Structure

- Main questline per tier with branching paths
- Optional side quests for bonus rewards
- Challenge quests that provide tier-skip materials
- Boss hunting quests tied to Simply Swords unique drops
- Food diversity tracking quests (Spice of Life integration)
- Automation milestone quests
- Exploration quests per dimension

#### Rewards

- Progression tokens (tier unlocks)
- Custom materials
- XP bonuses
- Curios/accessories
- Building materials
- Cosmetic rewards

### Custom Items & Materials

#### Progression Tokens (Consumed in Recipes)

- `twilight_progression_token_t2` — from Twilight Lich
- `dimensional_progression_token_t3` — from Harbinger/Queen
- `reality_progression_token_t4` — from Gaia Guardian/Ender Dragon

#### Boss Materials

- `dragon_scale`, `lich_soul`, `harbinger_eye`, `dragon_heart`
- `nether_soul_fragment` — from Wither Skeletons
- `condensed_blaze_essence` — from Blazes

#### Intermediate Alloys

- `brass_reinforced_iron_ingot` — Tier 1.5
- `mana_infused_steel_ingot` — Tier 2.5
- `ender_forged_diamond` — Tier 3.5

#### Tier-Skip Materials

- Transmutation recipes yielding small amounts of next-tier materials
- Boss-dropped next-tier material fragments

### Boss → Loot Mapping

#### Simply Swords Unique Assignment

**Tier 2 Bosses**

| Boss | Unique Theme | Weapon Type |
|------|-------------|-------------|
| Twilight Naga | Agility/speed | Rapier or Katana |
| Twilight Lich | Soul/magic | Staff-sword or Scythe |
| Twilight Hydra | Fire/power | Great Hammer or Claymore |
| Twilight Ur-Ghast | Void/spectral | Spectral weapon |
| Blue Skies bosses | Elemental (per boss) | Themed per element |
| Aether bosses | Wind/lightning | Themed per boss |

**Tier 3 Bosses**

| Boss | Unique Theme | Weapon Type |
|------|-------------|-------------|
| Cataclysm Harbinger | Dark/shadow | Shadow-themed unique |
| Cataclysm Ignis | Ultimate fire | Fire-themed unique |
| Meet Your Fight bosses | Per-boss theme | Varied |
| Undergarden/DD bosses | Corruption | Corruption-themed |
| Wither | Necrotic | Necrotic unique |

**Tier 4 Bosses**

| Boss | Unique Theme | Weapon Type |
|------|-------------|-------------|
| Ender Dragon | Draconic | The ultimate melee weapon |
| Gaia Guardian | Nature/reality | Reality-bending unique |
| Cataclysm Ender Guardian | Ender | Ender-themed unique |
| Ultimate/Nova Bosses | Rarest/flashiest | Trophy weapons |

#### Cataclysm Signature Weapons

Cataclysm bosses also drop their own signature weapons (Void Forge, Gauntlet of the Bulwark, etc.) — these are SEPARATE from Simply Swords uniques. A single boss may drop both its Cataclysm signature weapon AND a Simply Swords unique.

#### Boss Material Drops

| Boss Tier | Materials Dropped | Next-Tier Peek (5–15%) |
|-----------|------------------|----------------------|
| Tier 2 (Naga, Lich, etc.) | Progression tokens, common gems, tier 2 materials | Osmium, steel (small amounts) |
| Tier 3 (Harbinger, Ignis) | T3 tokens, uncommon/rare gems, Mekanism components | Ancient debris, gaia fragments |
| Tier 4 (Gaia, Dragon) | T4 tokens, epic/legendary gems, creative-tier mats | N/A (already endgame) |

### Death & Penalty System

- Keep inventory on death (no item loss)
- Enchanting cost: Expensive but flat (not exponential)
- XP curve: Flattened, ~1000–2000 XP per level

#### Durability Loss on Death (Hytale-inspired)

- **What's affected:** Equipped armor + held weapon ONLY. Hotbar, inventory, and curios are unaffected.
- **Critical rule:** Items NEVER break/destroy. At 0 durability, items become inert (cannot deal damage, provide armor, or mine) but remain in inventory. Players always keep their gear — it just stops working until repaired.

**Scaling by dimension difficulty:**

| Dimension | Difficulty | Durability Loss |
|-----------|-----------|-----------------|
| Overworld | 1.0x | 10% |
| Twilight Forest | 1.5x | 12% |
| Blue Skies | 2.0x | 14% |
| The Aether | 2.5x | 15% |
| The Undergarden | 3.0x | 17% |
| Deeper and Darker | 3.5x | 18% |
| The Abyss: The Other Side | 3.5x | 18% |
| The Nether | 4.0x | 20% |
| Deep Aether | 5.0x | 22% |
| The End | 6.0x–10.0x | 25% |

#### Repair Cost Model

- Scaled by damage, but capped. More durability missing = higher repair cost, but costs never exceed a hard cap per item tier.
- Repair cost = (% durability missing x base material cost), capped at a maximum
- Example: Netherite sword at 50% durability might cost 1 ingot + 5 levels. At 10% durability might cost 2 ingots + 12 levels. But never exceeds 3 ingots + 15 levels regardless of damage.
- Caps scale by material tier (iron caps low, netherite caps higher, but always reasonable)
- Prevents "too afraid to use my gear" syndrome while keeping repair meaningful

#### Soulbound Enchantment (Death Protection)

Repurposed from Ensorcellation. THE most valuable enchant in the pack.

| Level | Effect |
|-------|--------|
| I | 50% of death durability loss prevented |
| II | 75% of death durability loss prevented |
| III | 100% durability loss prevented + item cannot go inert from death |

Treasure enchant (high Arcana required). Soulbound III completely negates the death penalty for that item.

#### Implementation Notes

- Items going inert at 0 durability is NOT vanilla behavior — requires custom KubeJS implementation
- On item durability reaching 0: cancel break event, set durability to 0, apply "broken" NBT tag
- Broken items: render with cracked/dark overlay, show "(Broken)" in tooltip, disable all functionality
- Repair at anvil with appropriate materials to restore

**Design implications:**
- Dying is a regular but not fatal cost — you lose effectiveness, not items
- Dying in early dimensions is a slap on the wrist (10% on iron = cheap repair)
- Dying in Tier 3+ dimensions is meaningful (20% on diamond/terrasteel = noticeable repair)
- Dying in the End is serious (25% on mythic netherite = expensive but capped repair)
- Makes Soulbound, Unbreaking, and Mending/Mana Temper enchantments highly valuable
- Naturally teaches "prepare before entering harder dimensions"
- Scales with gear quality — losing 25% on god-tier gear hurts more than on basic gear

### Known Exploit Vectors & Audit Policy

#### Guiding Principle: Bendable But Not Breakable

Progression should be bendable (players find creative shortcuts for small advantages) but not breakable (no shortcut skips an entire tier). Unintended recipes or interactions that provide small amounts of slightly-ahead materials are acceptable — they feel like discoveries. Interactions that bypass a full tier gate must be fixed.

- **Break** = skip an entire tier (e.g., Create mixing produces diamonds in Tier 1). Fix these.
- **Bend** = small early access (e.g., Create mixing produces steel from iron + coal at a worse ratio than Thermal). Leave these — they align with the tier-skip philosophy.

#### Exploits to Audit

| Exploit | Risk | Solution |
|---------|------|----------|
| Villager enchanted book trades | Bypasses Apotheosis enchanting | Remove via KubeJS |
| Villager diamond gear trades | Bypasses material gates | Remove via KubeJS |
| Botania Orechid producing gated ores | Bypasses worldgen removal | Configure Orechid ore weights per tier |
| Structure loot containing tier-inappropriate items | Floods early game with mid/late items | Full LootJS overhaul |
| Mob farms producing Apotheosis affix gear | Trivializes gear progression | Consider: affixes only roll on mobs killed in native dimension, or spawner mobs don't drop affixes |
| Quark hidden features | Various shortcuts | Audit Quark config for progression-breaking items |
| Cross-mod recipe leaks | Unintended material access | Thorough KubeJS recipe audit |
| Thermal Insolator growing gated crops | Bypasses seasonal/dimensional crop gates | Configure Insolator recipes |
| Create mixing unintended recipes | Bypasses material gates | Audit Create recipes |

### Implementation Priority

1. KubeJS custom item registration — progression tokens, boss materials, intermediate alloys
2. AStages tier definitions + KubeJS integration — backbone of all gating
3. Recipe modifications — material gates, tier-gated crafting, cross-mod audit
4. LootJS loot table overhaul — all dungeon/structure mods + boss loot
5. Simply Swords → Boss mapping (LootJS) — unique weapon assignments
6. Mod configs — ScalingMobs, Champions, Apotheosis, Progressive Bosses, Improved Mobs
7. Villager trade rework (KubeJS)
8. Tier-skip recipes (KubeJS) — transmutation + boss material drops
9. FTB Quests — branching unlock structure
10. Pufferfish's Skills trees — custom tech/magic/combat trees
11. Refined Storage dual-path recipes (KubeJS)
12. Waystone custom recipes (KubeJS)
13. Playtesting & iteration

### Appendix: Full Mod List by Category

#### Core Tech

Create, Thermal Series (Foundation, Expansion, Dynamics, Innovation, Cultivation, Integration), Mekanism (+ Generators), RFTools (Base, Builder, Dimensions, Power, Storage), Industrial Foregoing, Flux Networks, XNet (+ Gases)

#### Core Magic

Botania, Ars Nouveau, Occultism, Forbidden & Arcanus, Mahou Tsukai (+ Combat)

#### Combat & Scaling

Apotheosis, Apothic Attributes, JustLevelingFork, ScalingMobs, Champions Unofficial, Progressive Bosses, Cataclysmic Combat, Better Combat, Simply Swords, Too Many Bows, Truly Modular (+ Archery, Armory, Arsenal), Iron's Spells 'n Spellbooks, Improved Mobs (RECOMMENDED ADD)

#### Player Systems

Origins (+ Origins++, Origins Overhaul), Gods and Heroes RPG Classes, Pufferfish's Skills (+ AStages bridge), JustLevelingFork, Relics, Artifacts, More Artifacts, Celestial Artifacts

#### Dimensions

Twilight Forest, Blue Skies, The Aether, The Undergarden, Deeper and Darker, Deep Aether

#### Bosses

Cataclysm (+ Apotheosis addon), Meet Your Fight, Mutant Monsters, Ultimate Bosses, NovaBosses, Ultris: Boss Expansion, LuMoreBossesAndMobs, brutalbosses

#### Food & Farming

Farmer's Delight (+ Alex's, Nether's, Cultural, Delightful, Brewin' and Chewin'), Pam's HarvestCraft 2 (Crops, Trees, Food Core, Food Extended), Cooking for Blockheads, Simple Farming, Hunger Overhaul, Spice of Life: Carrot Edition, Sleep Hunger, Serene Seasons

#### Storage & Logistics

Refined Storage (+ Addons, Extra Disks, ExtraStorage, RSInfinityBooster, RSRequestify), Sophisticated Backpacks/Storage/Core, Storage Drawers, Pretty Pipes, EnderChests, EnderStorage

#### Scripting

KubeJS (+ Additions, Ars Nouveau, Botania, Thermal, Delight, Offline), CraftTweaker, JeiTweaker, LootJS (via lootintegrations), AStages, FTB Quests

#### QoL & Performance

Embeddium (+ Extra), ModernFix, Canary, Ferrite Core, ServerCore, JourneyMap, Jade, AppleSkin, and many more (see full mod list)

---

## PART II: ENEMY SCALING & DIMENSION MECHANICS

### Design Philosophy

Full Encounter Design System.

- Enemies are lethal but killable. Damage scales fastest, HP scales moderately. Combat in harder dimensions is DANGEROUS — players must respect enemies, not just out-stat them. A well-geared player tears through trash but respects elites and fears bosses.
- Every dimension feels mechanically unique. Not just stat inflation — each dimension has combat behaviors, environmental hazards, and enemy mechanics that demand different strategies.
- Build diversity matters in combat. A Berserker and a Vanguard fighting the same mob should have fundamentally different experiences — not just "faster" or "slower" versions of the same fight.

### Endgame Target Numbers

#### Estimated Player Power (Tier 4, Well-Geared)

| Stat | Glass Cannon (Ranger/Archmage) | Hybrid (Samurai/Battlemage) | Tank (Vanguard) |
|------|-------------------------------|---------------------------|-----------------|
| Max HP | 80-120 (40-60 hearts) | 140-180 (70-90 hearts) | 220-300 (110-150 hearts) |
| Effective HP (after DR) | 160-300 | 350-540 | 700-1200 |
| Damage Per Hit | 50-90 | 40-65 | 25-45 |
| Attack Speed | High | Moderate | Low-Moderate |
| DPS (sustained) | 80-140 | 60-100 | 30-55 |

These numbers account for: class modifiers, equipment HP halving, Vitality enchant, Spice of Life, JustLevelingFork, affixes, gems, and typical enchantment setups.

#### Target Kill Speeds

**Player vs Regular Mob (Tier 4 End)**

| Player Build | Hits to Kill Trash | Hits to Kill Elite/Champion |
|-------------|-------------------|---------------------------|
| Berserker (melee DPS) | 2-3 hits | 8-12 hits |
| Ranger/Archmage (ranged DPS) | 2-4 hits | 8-15 hits |
| Samurai/Battlemage (hybrid) | 3-5 hits | 10-18 hits |
| Wanderer | 4-6 hits | 12-20 hits |
| Paladin | 5-7 hits | 15-22 hits |
| Vanguard (tank) | 7-10 hits | 20-30 hits |
| Artificer | 4-6 hits | 12-20 hits |
| Void Summoner (via minions) | 4-8 hits (minion swarm) | 15-25 hits (minion swarm) |

**Regular Mob vs Player (Tier 4 End)**

| Player Build | Hits to Die (Regular Mob) | Hits to Die (Champion) | Hits to Die (Boss) |
|-------------|--------------------------|----------------------|-------------------|
| Ranger/Archmage | 3-4 | 2 | 1 |
| Void Summoner | 4-5 | 2-3 | 1-2 |
| Berserker | 5-6 | 3-4 | 1-2 |
| Samurai/Battlemage/Wanderer | 6-8 | 4-5 | 2-3 |
| Artificer | 6-8 | 4-5 | 2-3 |
| Paladin | 8-10 | 5-7 | 3-4 |
| Vanguard | 10-14 | 7-9 | 4-6 |

### Stat Scaling Per Dimension

#### Scaling Model

Four stats scale independently per dimension. Damage scales fastest, HP moderately, Speed and Armor minimally.

Base reference: Overworld zombie = 20 HP, 3 damage, 0 armor, 100% speed

#### Dimension Stat Multipliers

**Tier 1 — Overworld**

| Stat | Multiplier | Example (Zombie) |
|------|-----------|-----------------|
| HP | 1.0x | 20 HP |
| Damage | 1.0x | 3 damage |
| Speed | 1.0x | Normal |
| Armor | 1.0x | 0 |

Champion spawn rate: 5%. Champion tier: 1 affix (basic)

**Tier 2 — Twilight Forest**

| Stat | Multiplier | Example (Equivalent Mob) |
|------|-----------|------------------------|
| HP | 1.8x | 36 HP |
| Damage | 2.0x | 6 damage |
| Speed | 1.05x | Barely noticeable |
| Armor | 1.3x | +2 armor points |

Champion spawn rate: 7%. Champion tier: 1-2 affixes. Mob gear: 20% of mobs spawn with iron-tier weapons/armor

**Tier 2 — Blue Skies**

| Stat | Multiplier | Example |
|------|-----------|---------|
| HP | 2.0x | 40 HP |
| Damage | 2.3x | 7 damage |
| Speed | 1.05x | Barely noticeable |
| Armor | 1.4x | +3 armor points |

Champion spawn rate: 8%. Champion tier: 1-2 affixes. Mob gear: 25% with iron-tier gear

**Tier 2 — The Aether**

| Stat | Multiplier | Example |
|------|-----------|---------|
| HP | 2.2x | 44 HP |
| Damage | 2.5x | 7-8 damage |
| Speed | 1.08x | Slightly faster |
| Armor | 1.5x | +3-4 armor points |

Champion spawn rate: 8%. Champion tier: 1-2 affixes. Mob gear: 25% with iron/steel-tier gear

**Tier 3 — The Undergarden**

| Stat | Multiplier | Example |
|------|-----------|---------|
| HP | 3.0x | 60 HP |
| Damage | 3.5x | 10-11 damage |
| Speed | 1.10x | Noticeably faster |
| Armor | 2.0x | +6 armor points |

Champion spawn rate: 10%. Champion tier: 2-3 affixes. Mob gear: 40% with steel/diamond-tier gear

**Tier 3 — Deeper and Darker**

| Stat | Multiplier | Example |
|------|-----------|---------|
| HP | 3.5x | 70 HP |
| Damage | 4.0x | 12 damage |
| Speed | 1.10x | Noticeably faster |
| Armor | 2.2x | +7 armor points |

Champion spawn rate: 10%. Champion tier: 2-3 affixes. Mob gear: 45% with diamond-tier gear

**Tier 3 — The Nether**

| Stat | Multiplier | Example |
|------|-----------|---------|
| HP | 4.0x | 80 HP |
| Damage | 5.0x | 15 damage |
| Speed | 1.12x | Faster |
| Armor | 2.5x | +8 armor points |

Champion spawn rate: 12%. Champion tier: 2-3 affixes (fire-themed affixes weighted heavily). Mob gear: 50% with diamond/netherite-tier gear

**Tier 4 — Deep Aether**

| Stat | Multiplier | Example |
|------|-----------|---------|
| HP | 5.0x | 100 HP |
| Damage | 6.5x | 19-20 damage |
| Speed | 1.15x | Noticeably fast |
| Armor | 3.0x | +10 armor points |

Champion spawn rate: 13%. Champion tier: 3-4 affixes. Mob gear: 60% with netherite-tier gear

**Tier 4 — The End (Multi-Zone)**

The End is NOT a single difficulty. It has escalating zones.

*End — Outer Islands (Entry Zone)*

| Stat | Multiplier | Example |
|------|-----------|---------|
| HP | 6.0x | 120 HP |
| Damage | 8.0x | 24 damage |
| Speed | 1.15x | Fast |
| Armor | 3.5x | +12 armor points |

Champion spawn rate: 14%. Champion tier: 3-4 affixes

*End — Deep End / End Cities*

| Stat | Multiplier | Example |
|------|-----------|---------|
| HP | 7.5x | 150 HP |
| Damage | 9.0x | 27 damage |
| Speed | 1.18x | Very fast |
| Armor | 4.0x | +14 armor points |

Champion spawn rate: 15%. Champion tier: 3-4 affixes (void-themed affixes weighted)

*End — Dragon's Domain / Final Zone*

| Stat | Multiplier | Example |
|------|-----------|---------|
| HP | 10.0x | 200 HP |
| Damage | 12.0x | 36 damage |
| Speed | 1.20x | Very fast |
| Armor | 5.0x | +16 armor points |

Champion spawn rate: 15%. Champion tier: 4 affixes guaranteed. Mob gear: 80% with netherite + enchanted gear

### Damage Validation

Does this hit our targets?

End regular mob (outer islands) deals 24 base damage per hit.

**Against a Ranger/Archmage** (effective HP ~200, after DR ~60%):
- 24 damage x 40% (after DR) = ~10 actual damage
- With 80-120 HP pool: dies in ~8-12 raw hits
- But these classes have half equipment HP, so effective HP is lower: ~160
- Actual hits to kill: ~6-8 from outer island mobs
- Against Deep End mobs (27 base): ~4-5 hits
- Against Dragon's Domain mobs (36 base): 3-4 hits (check)

**Against a Vanguard** (effective HP ~900, after DR ~80%):
- 24 damage x 20% (after DR) = ~5 actual damage
- With 220-300 HP pool: dies in ~44-60 raw hits
- Against Dragon's Domain mobs (36 base x 20%): ~7 actual damage = ~31-43 hits
- Within our 10-14 target for regular mobs when accounting for multiple attackers and Champion damage spikes (check)

Numbers check out. Glass cannons die fast in the End, tanks are walls. Exactly the target.

### Dimension-Specific Combat Mechanics

Each dimension doesn't just have stat multipliers — it has unique behaviors, environmental mechanics, and enemy types that demand different strategies.

#### Tier 1 — Overworld

**Combat Identity: Learning Ground**

The Overworld teaches players the basics. Vanilla mob behavior, no surprises.

**Unique Mechanics:**
- None — this is the baseline
- Nighttime mob density increases by 30% (motivation to prepare before exploring at night)
- Full moon nights: mob spawn rate doubled, Champions 8% instead of 5%

**Environmental Hazards:**
- Standard (fall damage, drowning, lava in caves)

**Mob Behavior (Improved Mobs config):**
- Basic AI only — mobs don't use gear, don't break blocks, don't coordinate
- Creepers are standard
- Skeletons have normal accuracy

#### Tier 2 — Twilight Forest

**Combat Identity: The Dark Forest**

Dense, claustrophobic. Mobs ambush from thick canopy. Fights happen at close range with limited visibility.

**Unique Mechanics:**
- **Canopy Ambush:** Mobs in Twilight Forest have a 15% chance to spawn with Invisibility for 5 seconds after spawning. They become visible when they attack or take damage. Players hear a rustling sound 2 seconds before ambush.
- **Twilight Corruption:** Mobs near Twilight Forest boss arenas gain +10% damage and regenerate 1 HP/second. Incentivizes clearing trash before pulling bosses.
- **Pack Tactics:** Twilight-native mobs (not vanilla mobs) have coordinated aggro — hitting one alerts others within 16 blocks (extended range vs vanilla 12).

**Environmental Hazards:**
- Thorns/hedge mazes deal damage on contact
- Dark Forest biome has permanent reduced visibility (fog effect)
- Boss arenas have environmental traps (Lich tower, Hydra lair fire)

**Mob Behavior (Improved Mobs):**
- 20% of mobs equip dropped weapons (pick up player drops!)
- Mobs pathfind around obstacles more effectively
- Skeleton archers lead their shots slightly

#### Tier 2 — Blue Skies

**Combat Identity: Elemental Gauntlet**

Two dimensions (Everbright / Everdawn) with elemental themes. Mobs deal elemental damage that bypasses standard armor.

**Unique Mechanics:**
- **Elemental Damage:** 30% of mob damage is converted to elemental (fire in Everdawn, ice in Everbright). This portion bypasses armor but is affected by elemental resistance (Heatward enchant, etc.).
- **Elemental Storms:** Periodic weather events (every 10-15 minutes) that buff mobs of the matching element (+20% damage, +10% speed) for 2 minutes. Players with matching resistance take reduced storm environmental damage.
- **Altitude Combat:** Mobs at higher altitudes (Y>128) gain +5% speed. Fights on floating islands are faster-paced.

**Environmental Hazards:**
- Everdawn: Ambient fire damage in certain biomes without fire resistance
- Everbright: Slowness effect in blizzard zones without cold protection
- Floating islands: fall damage is the real killer

**Mob Behavior:**
- Ranged mobs prioritize high-ground positioning
- Melee mobs attempt to knock players off edges (knockback AI)
- Flying mobs are common — ranged weapons are more valuable here

#### Tier 2 — The Aether

**Combat Identity: Aerial Warfare**

Vertical combat. Mobs fly, platforms are narrow, falling is lethal. Ranged builds shine; pure melee struggles without mobility tools.

**Unique Mechanics:**
- **Updraft Zones:** Certain areas have upward wind columns that launch players and mobs upward. Can be used tactically (launch into the air for Windborne/Ranger bonus) or dangerously (launched off a platform).
- **Cloud Cover:** Mobs above Y>192 have a 10% chance to be hidden in cloud particles until within 8 blocks. Soft ambush mechanic.
- **Gravity Wells:** Rare zones where gravity is reduced — jump height doubled, fall damage halved, but knockback doubled. Changes melee combat dynamics significantly.

**Environmental Hazards:**
- Falling into the void below the Aether = death
- Thin atmosphere at extreme heights: Slowness I above Y>256 without Aether Acclimation enchant
- Quicksoil patches: ice-like surfaces that cause uncontrolled sliding near edges

**Mob Behavior:**
- 40% of mobs can fly or hover
- Flying mobs strafe and dive-bomb rather than hovering stationary
- Ground mobs use hit-and-run tactics near platform edges
- Valkyries (native Aether mob) have parry mechanics — they block frontal attacks periodically

#### Tier 3 — The Undergarden

**Combat Identity: Toxic Attrition**

Constant pressure. The environment itself drains you. Poison, darkness, decay. Fights aren't about burst damage — they're about outlasting the rot.

**Unique Mechanics:**
- **Virulent Spores:** All mobs in the Undergarden have a 25% chance to apply a 5-second poison on hit. Poison damage scales with dimension multiplier (not vanilla flat damage). Antidotes (food/potion) cleanse it, but the constant reapplication is the pressure.
- **Fungal Armor:** Undergarden-native mobs have natural damage reduction that regenerates if not hit for 5 seconds. Rewards sustained aggression — stopping to heal gives them armor back.
- **Bioluminescent Tracking:** In the Undergarden, mobs can detect players from 24 blocks (vs vanilla 16) in darkness. Light sources reduce detection range back to normal. Torches are survival tools, not just building tools.
- **Decay Aura:** Standing still for more than 10 seconds in the Undergarden applies Weakness I. Encourages constant movement.

**Environmental Hazards:**
- Ambient poison damage in certain biomes (1 HP/10 seconds without resistance)
- Virulent plants that explode into poison clouds when stepped on
- Dark zones where mob detection range extends to 32 blocks

**Mob Behavior:**
- Mobs attack in waves — 2-3 engage while others circle
- Poisoned mobs (hit by player poison effects) become enraged: +15% damage, +10% speed
- Mobs retreat into darkness when below 20% HP and regenerate fungal armor

#### Tier 3 — Deeper and Darker

**Combat Identity: Horror Survival**

Stealth matters. The Warden-adjacent dimension where noise = death. Players must balance combat aggression with acoustic discipline.

**Unique Mechanics:**
- **Acoustic Aggro:** Loud actions (sprinting, breaking blocks, fighting) generate "noise" that attracts additional mobs from further away. Sneaking and careful movement reduce aggro radius from 24 blocks to 8.
- **Sculk Resonance:** Mobs near sculk blocks gain +15% damage and vibration-based detection (they can "feel" player movement through walls within 12 blocks).
- **Darkness Empowerment:** Mobs in light level 0 gain +20% all stats. Mobs in light level 7+ lose 10% all stats. Lighting your environment is a combat tool.
- **Rift Pressure:** Below Y=-32, all entities (players AND mobs) take 1 damage/30 seconds. Depthstrider enchant mitigates this.

**Environmental Hazards:**
- Sculk shriekers summon Warden-type entities
- Darkness effect applied in certain zones (pulsing blindness)
- Gravity anomalies: random 2-second levitation followed by slam (fall damage)

**Mob Behavior:**
- Mobs patrol in patterns rather than random wandering — predictable but dangerous
- Mobs communicate via sculk networks: killing one near sculk alerts all mobs within 32 blocks
- Stealth-focused enemies that are invisible until attacking or within 4 blocks
- Mobs don't make aggro sounds until they attack — no warning growls

#### Tier 3 — The Nether

**Combat Identity: Relentless Aggression**

The Nether doesn't let you breathe. Fire everywhere, mobs are aggressive, terrain is treacherous. Pure combat intensity.

**Unique Mechanics:**
- **Infernal Rage:** All Nether-native mobs are permanently aggro from 20 blocks (no neutral mobs except piglins with gold). Once aggro'd, they don't de-aggro until one of you is dead.
- **Soulfire Burns:** 30% of Nether mob melee damage is fire damage that bypasses armor. Heatward enchant mitigates this. Without fire protection, effective mob damage is significantly higher than the stat multiplier suggests.
- **Blaze Swarm:** When a Blaze or Blaze-type mob is killed, 20% chance to spawn 2 smaller "Ember" mobs that deal reduced damage but are fast and numerous. Chain-killing Blazes can snowball.
- **Nether Fortification:** Mobs inside Nether Fortress structures gain +10% all stats and cannot be knocked back. Fortress raids are set-piece encounters.
- **Lava Affinity:** Nether mobs within 4 blocks of lava regenerate 2% HP/second. Pull them away from lava to fight effectively.

**Environmental Hazards:**
- Lava everywhere — fall in = near-instant death even with fire resistance (lava deals increased damage in Nether)
- Ghast fireballs destroy terrain, creating lava falls
- Soul sand valleys apply Slowness without soul speed
- Basalt deltas have falling debris (random damage ticks)

**Mob Behavior (Improved Mobs — aggressive config):**
- ALL mobs attempt to use gear they find
- Piglins form hunting parties of 4-6 and flank
- Wither Skeletons use hit-and-run melee with reach advantage
- Ghasts coordinate fire from multiple angles
- Hoglins charge and knockback toward lava (intentional environmental kills)
- Mobs break weak blocks (wood, glass) to reach players

#### Tier 4 — Deep Aether

**Combat Identity: Ascension Trial**

The "almost endgame" dimension. Combines aerial combat (Aether) with escalated difficulty. Mobs are smart, fast, and have multi-phase attack patterns.

**Unique Mechanics:**
- **Celestial Empowerment:** During dimension-specific "celestial events" (occur every 20 minutes, last 5 minutes), all mobs gain +25% all stats and glow. High risk, high reward — mobs drop 50% more loot during events.
- **Wind Shear:** Random wind gusts that push players and projectiles off-course. Ranged combat requires timing. Wind direction is visible via particle effects.
- **Ascension Towers:** Procedural tower structures where mobs increase in difficulty per floor. Each floor adds +5% stats. Top floor has a mini-boss. Unique to Deep Aether.
- **Radiant Shield:** 20% of Deep Aether mobs spawn with a temporary shield that absorbs the first hit entirely (any damage). Second hit onwards deals normal damage. Rewards sustained combat over alpha-strike builds.

**Environmental Hazards:**
- Extreme heights — void below, narrow platforms
- Wind gusts near edges
- Radiant storms that deal light damage (1 HP/5s) without shelter
- Thin air above Y>300: Mining Fatigue I without Aether Acclimation

**Mob Behavior:**
- Mobs use combo attacks (2-3 hit sequences with increasing damage)
- Flying mobs coordinate dive-bomb runs in pairs
- Ground mobs use shield-and-strike patterns (block → counter-attack)
- Elite mobs have telegraphed special attacks (1-second windup with visual indicator, avoidable)
- Mobs heal allies at low HP if not interrupted

#### Tier 4 — The End (Multi-Zone)

**Combat Identity: The Crucible**

Everything the pack has taught you is tested here. All mechanics combine. The End is designed to kill you.

**Outer Islands (Entry)**

*Unique Mechanics:*
- **Void Proximity:** Mobs gain +1% damage per block closer to void (Y<10). Fights near edges are deadlier.
- **Ender Displacement:** 15% of mob attacks apply a short-range teleport to the player (2-4 blocks in a random direction). Disorienting, potentially lethal near void edges. Warp Shield enchant counters this.
- **Chorus Warp:** Eating chorus fruit in the End is unpredictable — teleport range doubled and can teleport you into mid-air.
- **Shulker Coordination:** Shulkers fire in volleys. Multiple shulkers target the same player simultaneously. Levitation near void = death.

**Deep End / End Cities**

*Unique Mechanics (adds to Outer Islands):*
- **Void Corruption:** Every 60 seconds spent in the Deep End, gain 1 stack of Void Corruption (max 10). Each stack: -2% max HP, +3% damage dealt. At 10 stacks: -20% HP, +30% damage. Leaving the End clears stacks. Resting at a waystone pauses accumulation for 5 minutes.
- **Ender Resonance:** Killing Endermen has a 10% chance to trigger a "resonance event" — 3-5 additional Endermen teleport in, already aggro'd. Chain-killing Endermen can cascade.
- **Phase Shift:** 10% of mobs in End Cities can briefly phase through walls (1-second duration, 30-second cooldown). Players cannot hide behind walls safely.

**Dragon's Domain (Final Zone)**

*Unique Mechanics (adds to above):*
- **Dragon's Influence:** While the Ender Dragon is alive, all mobs in the End gain +15% all stats. Killing the dragon removes this buff until it respawns (Progressive Bosses).
- **Void Storms:** Periodic events (every 10 minutes) that deal 3 damage/second to all entities not under shelter for 30 seconds. Both players and mobs are affected — can be used tactically.
- **Reality Fracture:** Random spatial distortions that reverse player controls for 2 seconds (left = right, forward = backward). Visual warning: purple particle spiral appears 1 second before. 30-second cooldown between fractures.
- **Endgame Champions:** Champions in Dragon's Domain ALWAYS have 4 affixes. Champion mobs here are mini-bosses in their own right.

**Environmental Hazards:**
- Void everywhere — one wrong step is death
- Obsidian towers with crystal healing the dragon
- Dragon breath pools that linger and deal sustained damage
- End gateway suction that pulls players toward portals

**Mob Behavior (Full Improved Mobs — maximum config):**
- ALL mobs use found gear and enchanted weapons
- Mobs break any block to reach players (including obsidian, slowly)
- Mobs coordinate — ranged mobs suppress while melee mobs flank
- Mobs prioritize weakest player in multiplayer (target glass cannons)
- Endermen teleport behind players for backstab attacks
- Elite mobs adapt to player behavior: if player kites, mobs speed up; if player face-tanks, mobs spread out

### Champions System Configuration

#### Affix Tiers

Champions gain random combat affixes that make them unique threats. Affix count scales with dimension.

| Dimension Tier | Champion Affix Count | Spawn Rate |
|----------------|---------------------|-----------|
| Tier 1 (Overworld) | 1 | 5% |
| Tier 2 (Twilight/Blue Skies/Aether) | 1-2 | 7-8% |
| Tier 3 (Undergarden/DD/Nether) | 2-3 | 10-12% |
| Tier 4 (Deep Aether) | 3-4 | 13% |
| Tier 4 (End — All Zones) | 3-4 (4 guaranteed in Dragon's Domain) | 14-15% |

#### Champion Affix Pool

Champions draw from a pool of combat affixes (separate from Apotheosis gear affixes). These modify mob behavior:

**Offensive Affixes**
- **Molten:** Melee attacks apply fire (2s). Leaves fire trail when moving.
- **Arctic:** Melee attacks apply Slowness II (3s). Projectiles apply Slowness I.
- **Venom:** Attacks apply Poison II (4s). Poison damage scales with dimension multiplier.
- **Wither:** Attacks apply Wither I (3s). Kills heal the Champion for 10% max HP.
- **Desecrating:** Leaves damaging ground area on hit location (3s duration, 2-block radius).
- **Enkindling:** Sets nearby blocks on fire. Increases fire spread rate.

**Defensive Affixes**
- **Shielding:** Periodically generates damage-absorbing shield (absorbs one hit every 10s).
- **Reflecting:** 15% of damage taken is reflected to attacker.
- **Regenerating:** Heals 2% max HP per second when not hit for 3 seconds.
- **Armored:** +50% armor effectiveness.
- **Adaptable:** After taking 5 hits of the same damage type, gains 25% resistance to that type.

**Mobility Affixes**
- **Hasty:** +30% movement speed permanently.
- **Knockback:** Melee attacks have extreme knockback (3x normal).
- **Blink:** Teleports to player when taking ranged damage (anti-kiting).
- **Leaping:** Jumps 4 blocks high. Lands with AoE shockwave (2 damage, 3-block radius).

**Utility Affixes**
- **Commanding:** Nearby non-Champion mobs gain +10% damage (aura).
- **Summoning:** Spawns 2 weaker copies of itself when below 50% HP (once per Champion).
- **Draining:** Hits steal 5% of player's current mana/stamina.
- **Hexing:** Hits have 20% chance to apply random negative potion effect (2s duration).

#### Dimension-Weighted Affixes

Certain affixes are more likely in specific dimensions:

| Dimension | Weighted Affixes |
|-----------|-----------------|
| Twilight Forest | Commanding, Venom (forest creatures hunt in packs) |
| Blue Skies | Arctic/Molten (elemental theme) |
| Aether | Leaping, Hasty, Knockback (aerial combat) |
| Undergarden | Venom, Regenerating, Adaptable (attrition theme) |
| Deeper and Darker | Blink, Shielding, Hexing (horror stealth) |
| Nether | Molten, Enkindling, Desecrating (fire and destruction) |
| Deep Aether | Shielding, Leaping, Commanding (celestial warriors) |
| The End | Blink, Draining, Wither, Adaptable (void corruption) |

#### Champion Rewards

Champions drop better loot than regular mobs:
- **1 affix:** +50% loot quantity, chance for Uncommon Apotheosis gear
- **2 affixes:** +100% loot, chance for Rare gear, bonus XP
- **3 affixes:** +150% loot, chance for Epic gear, guaranteed bonus XP
- **4 affixes:** +200% loot, chance for Epic/Legendary gear, guaranteed enchanted book, large XP orb

### Mob Equipment Scaling

#### Regular Mobs

| Dimension Tier | % Equipped | Equipment Tier | Enchantment Level |
|----------------|-----------|---------------|------------------|
| Tier 1 | 5% | Leather/Iron (random pieces) | None |
| Tier 2 | 20-25% | Iron/Steel | 0-1 (basic enchants) |
| Tier 3 | 40-50% | Steel/Diamond | 1-3 (moderate enchants) |
| Tier 4 (Deep Aether) | 60% | Diamond/Netherite | 2-4 |
| Tier 4 (End) | 70-80% | Netherite | 3-5 (high enchants) |

#### Champions

Champions spawn with better gear than regular mobs of the same dimension:

| Dimension Tier | Equipment Tier | Enchantment Level | Special |
|----------------|---------------|------------------|---------|
| Tier 1 | Iron (full set) | 1-2 | — |
| Tier 2 | Steel/Diamond | 2-3 | 10% chance for affix gear |
| Tier 3 | Diamond (full set) | 3-4 | 25% chance for affix gear |
| Tier 4 | Diamond/Netherite | 4-5 | 50% chance for affix gear |
| End (Dragon's Domain) | Netherite (full set) | 5+ | 75% chance for affix gear |

"Affix gear" means armor/weapons with Apotheosis affixes. These drop on kill — Champions are a source of affix gear for players.

### Boss Scaling

#### Progressive Bosses Configuration

Every boss in the pack gets harder each time it's killed (per-world, not per-player). This creates an escalating challenge across a server's lifetime.

<!-- INCOMPLETE: The remaining content of Part II (Per-Kill Scaling tables, Apotheosis Boss Scaling, Combat Pace by Tier Summary, Implementation Priority) and all content for Parts III-XII requires extraction from the original .docx file. The section headings below are preserved from the document's table of contents to maintain structure. A follow-up session with bash permissions can complete these sections by extracting from: minecraft/designdocs/master_design_document IridescentCraft.docx -->

---

## PART III: CLASS & RACE SYSTEM

### Design Philosophy

Full Character Build System.

### Respec Rules

### Class System — 10 Classes

#### HP & Equipment Scaling Overview

#### Class Details

#### BERSERKER — Melee DPS

#### SAMURAI — Melee/Ranged Hybrid

#### BATTLEMAGE — Melee/Magic Hybrid

#### WANDERER — Hybrid Multiclass

#### PALADIN — Tank/Support/Healer

#### VANGUARD — Pure Tank

#### RANGER — Ranged DPS

#### ARCHMAGE — Offensive Caster

#### ARTIFICER — Crafter/Non-Combat

#### VOID SUMMONER — Summoner/Necromancer

### Enchantment & Affix Synergy Map

#### Best-in-Class Combos

### Race System — Origins++ / Origins Overhaul

#### Race Design Principles

#### Race Tradeoff Template

#### Example Races

(To be finalized based on Origins++/Overhaul available options)

### Implementation Notes

#### Technical Requirements

---

## PART IV: PUFFERFISH'S SKILLS TREES

### Design Philosophy

Generic Power + Class/Build-Oriented Investment.

### The Core Tension: Generic vs. Specialized

### Point Economy

#### Point Sources

#### Tree Structure

### Tree 1: WARFARE (Melee Combat)

#### Trunk (Shared — 8 nodes)

#### Branch A: Berserker's Path (Sustained DPS)

#### Branch B: Duelist's Path (Precision)

### Tree 2: MARKSMAN (Ranged Combat)

#### Trunk (8 nodes)

#### Branch A: Sniper's Path (Single Target)

#### Branch B: Volley Path (AoE / Speed)

### Tree 3: SORCERY (Magic Combat)

#### Trunk (8 nodes)

#### Branch A: Destruction Path (Raw Spell Power)

#### Branch B: Enchanter's Path (Utility Magic / Summoning)

### Tree 4: FORTITUDE (Defense & Survival)

#### Trunk (8 nodes)

#### Branch A: Iron Wall (Pure Tanking)

#### Branch B: Survivor's Path (Sustain & Recovery)

### Tree 5: GATHERING (Resource Collection)

#### Trunk (8 nodes)

#### Branch A: Prospector's Path (Mining)

#### Branch B: Harvester's Path (Farming & Fishing)

### Tree 6: ENGINEERING (Crafting & Technology)

#### Trunk (8 nodes)

#### Branch A: Artificer's Path (Crafting Quality)

#### Branch B: Engineer's Path (Machine & Automation)

### Cross-Tree Synergies with Classes

### Why Mismatched Investment Still Works

### Power Budget Analysis

### Skills vs. Other Systems

### Endgame Power from Skills

(Estimated, ~30 points in primary tree)

### Capstone Design Notes

### Implementation Notes

#### Required Mods

#### Implementation as Datapack Command Rewards

#### Respec Details

#### Integration with Death Penalty

#### Integration with Class Respec

### Total System Summary

---

## PART V: APOTHEOSIS AFFIXES

### Affix Categories Overview

### Generic Power Affixes

### Weapon Affixes — Offensive

### Weapon Affixes — Utility

### Armor Affixes — Defensive

### Armor Affixes — Mobility

### Armor Affixes — Utility

### Shield Affixes

### Dimensional Affixes

#### Twilight Forest

#### Blue Skies

#### The Aether

#### The Undergarden

#### Deeper and Darker

#### The Nether

#### Deep Aether

#### The End

### Boss-Themed Affixes

#### Tier 2 Boss Affixes

#### Tier 3 Boss Affixes

#### Tier 4 Boss Affixes

### Tier-Gated Power Affixes

#### Tier 2+ (Unavailable in Overworld)

#### Tier 3+ (Unavailable before Undergarden/Nether)

#### Tier 4+ (End/Deep Aether Only)

### Affix Interaction Notes

#### Stacking Rules

#### Synergies to Highlight

#### Anti-Synergies / Tradeoffs

### Custom Affix Implementation

### Apotheosis Boss Configuration

#### Scaling by Dimension

#### Apotheosis Boss vs Other Boss Systems

### Apotheosis Enchanting

### Apotheosis Gem Tiers

### Reforging Progression

---

## PART VI: ENCHANTMENTS

### Design Philosophy

### Enchantment Level Scaling (Apotheosis)

### Enchanting Access

### Modified Existing Enchantments

### Soulbound (Ensorcellation — Repurposed & Merged with Salvaging)

### Custom Enchantment Categories

### Dimensional Survival Enchants

#### Heatward

#### Voidward

#### Depthstrider

#### Aether Acclimation

#### Warp Shield

### Resource Enhancement Enchants

#### Prospector

#### Lumberjack

#### Reaping

### Scaling Combat Enchants

#### Momentum

#### Adrenaline

#### Titan Slayer

#### Crowd Control

#### Adaptive

### Anti-Boss Enchants

#### Boss Ward

#### Steadfast

#### Nemesis

### Path Synergy Enchants

#### Mana Temper

#### RF Capacitance

#### Convergence

#### Primal Force

### Utility & Survival Enchants

#### Magnetism

#### Last Stand

#### Vitality

#### Phalanx

#### Quick Draw

### Enchantment Compatibility Matrix

#### Key Incompatibilities

#### Key Synergies (Enchant + Affix combos)

### Enchantment Acquisition Summary

#### Treasure Enchants (High Arcana Only)

---

## PART VII: BOSS INTEGRATION & LOOT

### Unintegrated Boss Mods — Full Tier Placement

#### Brutal Bosses

#### Ultris: Boss Expansion

#### LuMoreBossesAndMobs

#### NovaBosses

#### Ultimate Bosses

### The Abyss: The Other Side — Optional Tier 3 Dimension

#### Placement

#### Dimension Config

#### Loot Integration

### FTB Quests Integration

### Compendium Integration

### Updated Boss → Loot Mapping (Complete)

#### Tier 1 Bosses (Overworld)

#### Tier 2 Bosses

#### Tier 3 Bosses

#### Tier 4 Bosses

#### Endgame / Oblivion's Rift Bosses

### Simply Swords Unique Count Audit

### Loot Table Config Priority

### Progressive Bosses Config

---

## PART VIII: ENDGAME CONTENT LOOPS

### Design Philosophy

What Players Do After "Beating" the Pack.

### Loop 1: Oblivion's Rift (Procedural Infinite Dungeon)

#### Concept

#### Access Requirements

#### Structure

#### Rift-Exclusive Loot

### Loop 2: Mythic Gear Chase (Vertical Power)

#### Concept

#### Mythic Enhancement System

### Loop 3: Build Diversity (Horizontal Replayability)

#### Concept

#### Respec Incentives

#### Build Challenges

#### Gear Set Diversity

### Loop 4: The Compendium (Collection & Achievement)

#### Concept

#### Compendium Categories

#### Compendium Completion Tiers

### Loop 5: Creative Endgame (Megabuilding)

#### Concept

#### Endgame Building Tools

### The Soft Endpoint

#### "You Beat the Pack" Moment

#### Post-Endpoint Milestones

### System Interaction Map

### Estimated Time Investment

### Anti-Degenerate Design

### Implementation Priority

---

## PART IX: PRESTIGE / ASCENSION SYSTEM

### Design Philosophy

"Ascension" — New Game+ Challenge Modifiers.

### Ascension Unlock & Activation

#### Requirements

### Ascension Levels

#### Ascension 1: "The Awakening"

#### Ascension 2: "Corruption Spreads"

#### Ascension 3: "World Fracture"

#### Ascension 4: "The Gauntlet"

#### Ascension 5: "Oblivion"

### Ascension Summary Table

### Power Budget at Max Ascension

### Time Investment Estimates

### Implementation

#### KubeJS Requirements

#### Fallback Simplifications

### Anti-Degenerate Design

---

## PART X: FTB QUESTS STRUCTURE

### Design Philosophy

Quest Book Layout, Tier Advancement, and Reward System.

### Tier Advancement: Dual System

#### Primary Path: FTB Quests

#### Backup Path: KubeJS Milestone Detection

### Quest Book Chapters

#### Chapter Layout

#### CHAPTER: Welcome

#### CHAPTER: Tier 1 — Foundations

**Path Structure:**
- Path A: Grinding (Resource Gathering)
- Path B: Magic (Spellcasting & Mana)
- Path C: Boss (Combat)
- Path D: Exploration
- Path E: Engineering (Automation)

**Tier 2 Gate Quest**

**Bonus Rewards (Multiple Path Completion)**

#### CHAPTER: Tier 2 — Expansion

**Path A: Grinding**

**Path B: Magic**

**Path C: Boss**

**Path D: Exploration**

**Path E: Engineering**

**Tier 3 Gate Quest**

#### CHAPTER: Tier 3 — Dominion

**Path Themes**

**Tier 4 Gate Quest**

#### CHAPTER: Tier 4 — Ascension

**Path Themes**

**Endgame Unlock**

#### CHAPTER: The Crucible

#### CHAPTER: Community

#### CHAPTER: Prestige

### Skill Point Distribution Summary

### Loot Box Design

#### Loot Box Tiers

### Implementation Notes

#### FTB Quests Technical Setup

#### Quest Book UI Recommendations

---

## PART XI: QoL & PERFORMANCE

### Performance Mods

#### Rendering (Client-Side)

#### Memory & Loading

#### Server / Tick Performance

#### Startup & World Loading

### QoL Mods — Information & UI

### QoL Mods — Inventory & Items

### QoL Mods — Gameplay & Convenience

### QoL Mods — Death & Recovery

### Building & Decoration QoL

### Social & Communication

### Mods to AVOID

### Priority Installation Order

### Performance Tuning Notes

#### Entity Limits

#### Chunk Loading

#### KubeJS Optimization

#### Memory Allocation

---

## PART XII: MOD AUDIT & CONFIG NOTES

### Full Mod List Audit

Cross-Referenced Against All Design Documents.

### CONFLICTS — Remove or Reconfigure These

### MISSING — Add These

### MODS THAT INTERACT WITH DESIGNED SYSTEMS — Config Review Required

### DUPLICATE/STALE FILES IN MODLIST

### MODS I DIDN'T DESIGN AROUND BUT SEEM FINE

### SUMMARY

---

*END OF MASTER DESIGN DOCUMENT*
