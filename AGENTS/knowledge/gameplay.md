# Screeps Gameplay Guide

## Overview

Welcome to Screeps! Screeps is a massive multiplayer online real-time strategy game where you write JavaScript to control your colony. Unlike other RTS games, your units (creeps) can react to events without your participation – provided you have programmed them properly.

---

## Introduction

### What Kind of Game is Screeps

Screeps is a MMO RTS game where each player creates their own colony in a **single persistent world** shared by all players. Your colony can mine **resources**, build **units**, conquer **territory**. As you conquer more territory, your influence grows, but so does competition from other players.

**Key features:**
- **Programming-based**: You write JavaScript to control your units
- **Persistent world**: The game runs 24/7 even when you're offline
- **No grind**: Check once in a while, your code runs continuously
- **Single world**: All players share the same world (divided into shards)

### Game World

The world consists of interconnected **rooms** (50x50 cells each). Rooms may have 1-4 exits to other rooms. The world is separated into **shards** connected by intershard portals (Z-axis of the world).

**Room terrain types:**
- **Plain land**: Movement cost 2
- **Swamps**: Movement cost 10
- **Walls**: Block all movement

**Player-built structures:**
- **Roads**: Movement cost 1 (deteriorate, need repair)
- **Constructed walls**: Can be attacked/destroyed
- **Ramparts**: Only your creeps can pass; creeps inside cannot be attacked until rampart is destroyed (deteriorate over time)

### Your Colony

**Energy Sources** - Main resource, harvested by WORK creeps. Regenerates 300 energy every 300 ticks.

**Spawns** - Colony centers. Accumulate energy to create creeps. Max 3 spawns per room. Building 3 spawns = conquering the room.

**Extensions** - Allow spawning more expensive creeps (each holds 50 energy). Available based on Room Controller Level (RCL).

**Safe Mode** - New rooms start in safe mode for 20,000 ticks (no hostile actions allowed against you).

---

## Creeps

### Body Parts

Creeps are built from up to 50 body parts of 7 types:

| Part | Cost | Function |
|------|------|----------|
| `WORK` | 100 | Harvest, build, repair, upgrade controller |
| `MOVE` | 50 | Movement (reduces fatigue by 2/tick) |
| `CARRY` | 50 | Carry up to 50 resource units |
| `ATTACK` | 80 | Short-range attack (30 damage/tick) |
| `RANGED_ATTACK` | 150 | Ranged attack (10 damage/tick, range 3) |
| `HEAL` | 250 | Heal self/others (12/tick melee, 4/tick ranged) |
| `CLAIM` | 600 | Claim/reserve controllers, attack controllers |
| `TOUGH` | 10 | Extra HP only (100 HP per part) |

**Standard spawn**: 300 energy capacity. Need extensions for larger creeps.

### Movement

- Each non-MOVE part generates fatigue: 1 on roads, 2 on plains, 10 on swamp
- Each MOVE part reduces fatigue by 2/tick
- **Max speed** (1 square/tick): Need equal MOVE parts to other parts
- Empty CARRY parts generate no fatigue

### Damage & Lifetime

- 100 HP per body part
- Parts take damage in order specified during spawn
- **Lifetime**: 1500 ticks (~30-60 minutes), then dies of old age
- CLAIM creeps: 600 ticks lifetime, cannot be renewed

---

## Control

### Global Control Level (GCL)

Your main progression metric. Affects:
1. **CPU Limit**: Base 20 CPU, +10 per GCL (max 300 with CPU unlock)
2. **Room Limit**: Can control GCL rooms simultaneously

GCL never decreases - even if you lose all rooms, you keep your GCL.

### Room Controller Level (RCL)

Each room has a Controller. Upgrade with `Creep.upgradeController` using energy.

| RCL | Energy | Structures Unlocked |
|-----|--------|---------------------|
| 0 | — | Roads, 5 Containers |
| 1 | 200 | +1 Spawn |
| 2 | 45,000 | +5 Extensions (50), Ramparts (300K), Walls |
| 3 | 135,000 | +10 Extensions, Ramparts (1M), +1 Tower |
| 4 | 405,000 | +20 Extensions, Ramparts (3M), +Storage |
| 5 | 1,215,000 | +30 Extensions, Ramparts (10M), +2 Towers, +2 Links |
| 6 | 3,645,000 | +40 Extensions, Ramparts (30M), +3 Links, +Extractor, +3 Labs, +Terminal |
| 7 | 10,935,000 | +50 Extensions (100), Ramparts (100M), +3 Towers, +4 Links, +6 Labs, +Factory, +Power Spawn |
| 8 | — | +60 Extensions (200), Ramparts (300M), +6 Towers, +6 Links, +10 Labs, +Observer, +Nuker |

### Controller Mechanics

- **Downgrade**: Unupgraded controllers lose ticks (20K at RCL1 to 150K at RCL8)
- **Attack**: `Creep.attackController` reduces downgrade timer
- **Reserve**: `Creep.reserveController` reserves neutral rooms (max 5000 ticks)
- **Safe Mode**: Activate with `StructureController.activateSafeMode` (1 per level + ghodium)

---

## Defense

### Safe Mode
- **Duration**: 20,000 ticks
- **Activations**: 1 per RCL level + ghodium-generated
- **Limit**: 1 room per shard at a time
- **Use**: Last resort when other defenses fail

### Passive Defense

**Walls**
- Built at RCL 2+, max 300M HP
- Block ALL creeps (yours and enemies)
- Must be built 2+ squares from room edges
- Repair with WORK creeps

**Ramparts**
- Built at RCL 2+, max HP based on RCL
- Block hostile creeps only
- Your creeps can stand on them and attack safely
- **Decay**: Lose HP every few ticks, need constant repair

### Active Defense

**Towers** (RCL 3+)
- Range: Entire room (damage falls off with distance)
- Actions (10 energy each): `attack`, `heal`, `repair`
- Place near expected combat zones

```javascript
function defendRoom(roomName) {
    const hostiles = Game.rooms[roomName].find(FIND_HOSTILE_CREEPS);
    if(hostiles.length > 0) {
        const towers = Game.rooms[roomName].find(
            FIND_MY_STRUCTURES, {filter: {structureType: STRUCTURE_TOWER}});
        towers.forEach(tower => tower.attack(hostiles[0]));
    }
}
```

**Creep Defenders**
- Most effective against coordinated attacks
- Use ramparts for protection
- Spawn on-demand during sieges (not continuously)

### NPC Invaders

Spawn when ~100K energy mined in a room. Appear at exits to **neutral** rooms only.

**Types:**
- **Light** (RCL < 4): Small melee/ranged/healer
- **Heavy** (RCL ≥ 4): Large variants
- **Raids**: 10% chance of 2-5 creeps with boosts

**Strongholds**: NPC bases in sectors. Destroy to stop invaders. Contain loot.

---

## Respawning & Start Areas

### Initial Spawn
- Choose any neutral room with energy source
- **Recommended**: 2-source room in Start Area
- Starts with 300 energy + 1 energy/tick refill (stops at 300)

### Respawn
- 180 second cooldown
- **Keeps your GCL** - never lost!
- Use when: Bad start location, wiped out, want better position
- High GCL = instant multi-room claim after respawn

### Start Areas

**Novice Areas** (Green)
- Walled off from world
- GCL ≤ 3 only
- Max 3 claimed rooms
- No safe mode cooldown
- No nukes
- Walls fall after timer → becomes normal room

**Respawn Areas** (Blue)
- Any GCL
- Only restriction: No nukes
- Claim up to GCL rooms

---

## Resources

### Energy
- **Source**: `Source` objects in most rooms
- **Harvest**: WORK creep + `harvest()`
- **Use**: Spawning, building, upgrading, trading

### Minerals
- **Source**: `Mineral` deposits (1 per room, 7 types: H,O,U,L,K,Z,X)
- **Extract**: Build `StructureExtractor` (RCL 6) + WORK creep
- **Process**: Combine in `StructureLab` (3 labs: 2 reagents + 1 product)
- **Boosts**: Apply compounds to creep parts for enhanced abilities

**Mineral Compounds** (3 tiers + base):

| Compound | Formula | Body Part | Effect |
|----------|---------|-----------|--------|
| UH | U+H | ATTACK | +100% attack |
| UO | U+O | WORK | +200% harvest |
| KH | K+H | CARRY | +50 capacity |
| KO | K+O | RANGED_ATTACK | +100% ranged |
| LH | L+H | WORK | +50% build/repair |
| LO | L+O | HEAL | +100% heal |
| ZH | Z+H | WORK | +100% dismantle |
| ZO | Z+O | MOVE | +100% fatigue reduction |
| GH | G+H | WORK | +50% upgrade |
| GO | G+O | TOUGH | -30% damage |

*Tier 2 adds OH to tier 1, Tier 3 adds X (catalyst) to tier 2*

**Boost Cost**: 30 mineral + 20 energy per body part

### Commodities (Trade Resources)

**Raw Deposits** (Highway rooms): Metal, Silicon, Biomass, Mist (1 per quadrant)

**Factory** (RCL 7) produces commodities:
- **Basic**: Bars, Oxidants, Reductants, Purifiers, Batteries (any factory level)
- **Regional**: Wire, Cell, Alloy, Condensate (from deposits)
- **Higher**: Require Operator with `OPERATE_FACTORY` power

**4 Production Chains:**
- **Mechanical** (Metal) → Tube → Fixtures → Frame → Hydraulics → Machine
- **Biological** (Biomass) → Phlegm → Tissue → Muscle → Organoid → Organism
- **Electronic** (Silicon) → Switch → Transistor → Microchip → Circuit → Device
- **Mystical** (Mist) → Concentrate → Extract → Spirit → Emanation → Essence

### Power
- **Source**: `StructurePowerBank` in highway rooms (destroy for power)
- **Process**: `StructurePowerSpawn.processPower` (1 power + 50 energy)
- **Result**: Global Power Level (GPL) → Power Creeps

---

## Market System

### Basics
- **Terminal** (RCL 6): Instant resource transfer between rooms
- **Currency**: Credits (account-bound)
- **Orders**: Buy/Sell visible to all players
- **Fee**: 5% on order creation

### Order Flow
1. Create order (specify terminal, resource, amount, price)
2. Other player executes deal from their terminal
3. Energy transfer cost paid by **deal executor** (not order owner)
4. Credits transfer automatically

### NPC Terminals
- At highway crossroads (W0N0, W10N0, etc.)
- Limited resources, restock periodically
- Not best prices but always available

---

## Power Creeps

**Immortal hero units** (3 classes):

| Class | Role |
|-------|------|
| **Operator** | Base management / sabotage |
| **Commander** | Team support / creep buffs |
| **Executor** | Solo economy/combat |

- **Levels**: 0-25, 1 GPL per level
- **Skills**: Choose powers at each level
- **Death**: 8-hour cooldown, then respawn at any Power Spawn
- **Renew**: `PowerCreep.renew` at Power Spawn/Power Bank
- **Room Access**: Any room or power-enabled controller

**Operator Powers** (examples):
- `GENERATE_OPS`: Generate ops resource
- `OPERATE_SPAWN`: Reduce spawn energy cost
- `OPERATE_TOWER`: Increase tower damage
- `OPERATE_FACTORY`: Enable factory production levels
- `DISRUPT_SPAWN/Tower/Source/Terminal`: Offensive powers
- `SHIELD`: Temporary invulnerability
- `REGEN_SOURCE/MINERAL`: Resource regeneration

---

## Structure Reference

| Structure | RCL | Key Properties |
|-----------|-----|----------------|
| Spawn | 1 | Create creeps, 300 energy |
| Extension | 2 | Extra spawn energy (50→200) |
| Road | 0 | Movement cost 1 |
| Constructed Wall | 2 | 300M max HP |
| Rampart | 2 | RCL-based max HP, decays |
| Tower | 3 | Attack/heal/repair, 10 energy |
| Storage | 4 | 1M capacity |
| Link | 5 | Transfer energy (800 cap) |
| Extractor | 6 | Harvest minerals |
| Lab | 6 | Mineral reactions, boosts |
| Terminal | 6 | Market, inter-room transfer |
| Factory | 7 | Commodities production |
| Power Spawn | 7 | Process power, spawn PCs |
| Observer | 8 | View remote rooms (10 range) |
| Nuker | 8 | Launch nukes (10 room range) |
| Container | 0 | 2K capacity, decays |

---

## Key Constants

```javascript
// Body part costs
BODYPART_COST: { move: 50, work: 100, carry: 50, attack: 80, 
  ranged_attack: 150, heal: 250, tough: 10, claim: 600 }

// Creep lifetime
CREEP_LIFE_TIME: 1500
CREEP_CLAIM_LIFE_TIME: 600

// Controller levels
CONTROLLER_LEVELS: {1: 200, 2: 45000, 3: 135000, 4: 405000, 
  5: 1215000, 6: 3645000, 7: 10935000}

// Resource constants
RESOURCE_ENERGY, RESOURCE_POWER, RESOURCE_HYDROGEN, RESOURCE_OXYGEN,
RESOURCE_UTRIUM, RESOURCE_LEMERGIUM, RESOURCE_KEANIUM, RESOURCE_ZYNTHIUM,
RESOURCE_CATALYST, RESOURCE_GHODIUM, RESOURCE_OPS, etc.

// Error codes
OK: 0, ERR_NOT_OWNER: -1, ERR_NO_PATH: -2, ERR_BUSY: -4,
ERR_NOT_ENOUGH_ENERGY: -6, ERR_INVALID_TARGET: -7, ERR_FULL: -8,
ERR_NOT_IN_RANGE: -9, ERR_INVALID_ARGS: -10, ERR_TIRED: -11,
ERR_NO_BODYPART: -12
```

---

## Next Steps

1. **Tutorial**: Start at `https://screeps.com/a/#!/sim/tutorial`
2. **API Reference**: See `api.md` for complete method documentation
3. **Scripting Guide**: See `scripting.md` for code architecture
4. **Community**: Discord at `http://chat.screeps.com`