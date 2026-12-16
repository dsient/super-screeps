# Screeps API Reference

Complete reference of all game objects, methods, and prototypes.

---

## Global Objects

### Game

Main global object containing all gameplay information.

**Properties:**
```javascript
Game.constructionSites    // object<string, ConstructionSite>
Game.creeps               // object<string, Creep>
Game.flags                // object<string, Flag>
Game.gcl                  // { level, progress, progressTotal }
Game.gpl                  // { level, progress, progressTotal }
Game.map                  // Game.map object
Game.market               // Game.market object
Game.powerCreeps          // object<string, PowerCreep>
Game.resources            // object<ResourceConstant, number>
Game.rooms                // object<string, Room>
Game.shard                // Game.shard object
Game.spawns               // object<string, StructureSpawn>
Game.structures           // object<string, Structure>
Game.time                 // number - current game tick
```

**Methods:**
```javascript
Game.getObjectById(id)                    // → GameObject | null
Game.notify(message, [groupInterval])     // → undefined
```

### Game.cpu

CPU usage information and control.

**Properties:**
```javascript
Game.cpu.limit           // number - assigned CPU limit
Game.cpu.tickLimit       // number - available CPU this tick
Game.cpu.bucket          // number - accumulated CPU (max 10000)
Game.cpu.shardLimits     // object<string, number> - per-shard limits
Game.cpu.unlocked        // boolean - full CPU unlocked?
Game.cpu.unlockedTime    // number - unlock expiration timestamp
```

**Methods:**
```javascript
Game.cpu.getHeapStatistics()   // → object (v8 heap stats)
Game.cpu.getUsed()             // → number - CPU used this tick
Game.cpu.halt()                // → undefined - reset runtime
Game.cpu.setShardLimits(limits) // → error code
Game.cpu.unlock()              // → error code - unlock 24h CPU
Game.cpu.generatePixel()       // → error code - 1 pixel for 10000 bucket CPU
```

### Game.map

World map navigation and visualization.

**Methods:**
```javascript
Game.map.describeExits(roomName)              // → object<exitConstant, roomName> | null
Game.map.findExit(fromRoom, toRoom, [opts])   // → exitConstant | error code
Game.map.findRoute(fromRoom, toRoom, [opts])  // → array<{exit, room}> | error code
Game.map.getRoomLinearDistance(room1, room2, [continuous]) // → number
Game.map.getRoomTerrain(roomName)             // → Room.Terrain
Game.map.getTerrainAt(x, y, roomName)         // → 'plain'|'swamp'|'wall' (deprecated)
Game.map.getWorldSize()                       // → number
Game.map.hasTerminalConnection(room1, room2)  // → boolean
Game.map.isRoomAvailable(roomName)            // → boolean (deprecated)
Game.map.getRoomStatus(roomName)              // → {status, timestamp}
```

**Game.map.visual** - Map visualizations (debug only, 1000KB/tick limit):
```javascript
Game.map.visual.line(pos1, pos2, [style])
Game.map.visual.circle(pos, [style])
Game.map.visual.rect(topLeftPos, width, height, [style])
Game.map.visual.poly(points, [style])
Game.map.visual.text(text, pos, [style])
Game.map.visual.clear()
Game.map.visual.getSize()     // → number (bytes)
Game.map.visual.export()      // → string
Game.map.visual.import(val)   // → MapVisual
```

### Game.market

Market system for trading resources.

**Properties:**
```javascript
Game.market.credits                    // number
Game.market.incomingTransactions       // array<Transaction>
Game.market.outgoingTransactions       // array<Transaction>
Game.market.orders                     // object<string, Order>
```

**Methods:**
```javascript
Game.market.calcTransactionCost(amount, roomName1, roomName2)  // → number (energy cost)
Game.market.cancelOrder(orderId)                                // → error code
Game.market.changeOrderPrice(orderId, newPrice)                // → error code
Game.market.createOrder({type, resourceType, price, totalAmount, roomName?}) // → error code
Game.market.deal(orderId, amount, [yourRoomName])              // → error code
Game.market.extendOrder(orderId, addAmount)                    // → error code
Game.market.getAllOrders([filter], [roomName])                 // → array<Order>
Game.market.getHistory([resourceType])                         // → array<HistoryEntry>
Game.market.getOrderById(id)                                   // → Order | null
```

### Game.shard

Current shard information.

```javascript
Game.shard.name      // string
Game.shard.type      // 'normal'
Game.shard.ptr       // boolean
Game.shard.access    // boolean (restricted shards)
Game.shard.accessTime // number (timestamp)
Game.shard.activateAccess()  // → error code
```

### Memory

Global persistent storage (2MB limit, JSON-serialized).

```javascript
Memory.creeps    // object<string, CreepMemory>
Memory.rooms     // object<string, RoomMemory>
Memory.spawns    // object<string, SpawnMemory>
// ... any custom data
```

**RawMemory** - Low-level memory access:
```javascript
RawMemory.get()                    // → string
RawMemory.set(value)               // → undefined
RawMemory.segments                 // object<number, string>
RawMemory.foreignSegment           // {username, id, data}
RawMemory.interShardSegment        // string (deprecated)
RawMemory.setActiveSegments(ids)   // → undefined
RawMemory.setActiveForeignSegment(username, [id]) // → undefined
RawMemory.setDefaultPublicSegment(id)             // → undefined
RawMemory.setPublicSegments(ids)                  // → undefined
```

### InterShardMemory

Cross-shard communication (100KB per shard).

```javascript
InterShardMemory.getLocal()        // → string
InterShardMemory.setLocal(value)   // → undefined
InterShardMemory.getRemote(shard)  // → string
```

### PathFinder

High-performance pathfinding (C++ native).

```javascript
PathFinder.search(origin, goal, [opts])  // → {path, ops, cost, incomplete}
PathFinder.CostMatrix                    // Constructor
```

**Options:**
```javascript
{
  roomCallback: function(roomName) { return CostMatrix | false; },
  plainCost: 1,           // default 1
  swampCost: 5,           // default 5
  flee: false,            // default false
  maxOps: 2000,           // default 2000
  maxRooms: 16,           // default 16, max 64
  maxCost: Infinity,      // default Infinity
  heuristicWeight: 1.2    // default 1.2
}
```

**CostMatrix Methods:**
```javascript
costMatrix.set(x, y, cost)
costMatrix.get(x, y)
costMatrix.clone()
PathFinder.CostMatrix.deserialize(buf)  // static
costMatrix.serialize()                  // → ArrayBuffer
```

---

## Game Objects

### Room

Represents a game room.

**Properties:**
```javascript
room.name                 // string
room.energyAvailable      // number
room.energyCapacityAvailable // number
room.controller           // StructureController | null
room.storage              // StructureStorage | null
room.terminal             // StructureTerminal | null
room.memory               // RoomMemory
room.visual               // RoomVisual (debug)
```

**Methods:**
```javascript
room.find(type, [opts])                    // → array<GameObject>
room.findExitTo(roomName)                  // → exitConstant | error code
room.createConstructionSite(x, y, type)    // → error code
room.createConstructionSite(pos, type)     // → error code
room.createFlag(x, y, [name], [color], [secondaryColor]) // → string | error code
room.getPositionAt(x, y)                   // → RoomPosition
room.lookAt(x, y)                          // → array<LookResult>
room.lookAtArea(x1, y1, x2, y2, [asArray]) // → object | array
```

**Find Constants:**
```javascript
FIND_EXIT_TOP, FIND_EXIT_RIGHT, FIND_EXIT_BOTTOM, FIND_EXIT_LEFT
FIND_CREEPS, FIND_MY_CREEPS, FIND_HOSTILE_CREEPS
FIND_SOURCES_ACTIVE, FIND_SOURCES
FIND_DROPPED_RESOURCES
FIND_STRUCTURES, FIND_MY_STRUCTURES, FIND_HOSTILE_STRUCTURES
FIND_FLAGS, FIND_CONSTRUCTION_SITES
FIND_MY_SPAWNS, FIND_HOSTILE_SPAWNS
FIND_MY_CONSTRUCTION_SITES, FIND_HOSTILE_CONSTRUCTION_SITES
FIND_MINERALS, FIND_NUKES, FIND_TOMBSTONES
FIND_POWER_CREEPS, FIND_MY_POWER_CREEPS, FIND_HOSTILE_POWER_CREEPS
FIND_DEPOSITS, FIND_RUINS
```

### RoomPosition

Position in a room (x: 0-49, y: 0-49).

```javascript
new RoomPosition(x, y, roomName)
pos.x, pos.y, pos.roomName
pos.isEqualTo(pos)
pos.isNearTo(pos)           // range ≤ 1
pos.inRangeTo(pos, range)
pos.getRangeTo(pos)         // Chebyshev distance
pos.getDirectionTo(pos)     // direction constant
pos.findClosestByRange(type, [opts])
pos.findClosestByPath(type, [opts])
pos.findInRange(type, range, [opts])
pos.look()                  // → array<LookResult>
pos.createConstructionSite(type)  // → error code
pos.createFlag([name], [color], [secondaryColor]) // → string | error code
```

**Direction Constants:**
```javascript
TOP: 1, TOP_RIGHT: 2, RIGHT: 3, BOTTOM_RIGHT: 4,
BOTTOM: 5, BOTTOM_LEFT: 6, LEFT: 7, TOP_LEFT: 8
```

### Room.Terrain

Static terrain data.

```javascript
terrain.get(x, y)  // → TERRAIN_MASK_WALL(1) | TERRAIN_MASK_SWAMP(2) | 0
```

### RoomVisual

Room visualizations (debug, per-room, 512KB/tick).

```javascript
new RoomVisual([roomName])
visual.line(pos1, pos2, [style])
visual.circle(pos, [style])
visual.rect(topLeftPos, width, height, [style])
visual.poly(points, [style])
visual.text(text, pos, [style])
visual.clear()
visual.getSize()      // → number
visual.export()       // → string
visual.import(val)    // → RoomVisual
```

---

## Creeps

### Creep

Your game units.

**Properties:**
```javascript
creep.body              // array<{type, boost?, hits}>
creep.carry             // DEPRECATED - use store
creep.carryCapacity     // DEPRECATED - use store.getCapacity()
creep.fatigue           // number
creep.hits              // number
creep.hitsMax           // number
creep.id                // string
creep.memory            // CreepMemory (alias Memory.creeps[name])
creep.my                // boolean
creep.name              // string
creep.owner             // {username}
creep.saying            // string
creep.spawning          // boolean
creep.store             // Store
creep.ticksToLive       // number
```

**Methods:**
```javascript
creep.attack(target)                    // → error code
creep.attackController(target)          // → error code
creep.build(target)                     // → error code
creep.cancelOrder(methodName)           // → error code
creep.claimController(target)           // → error code
creep.dismantle(target)                 // → error code
creep.drop(resourceType, [amount])      // → error code
creep.generateSafeMode(target)          // → error code
creep.getActiveBodyparts(type)          // → number
creep.harvest(target)                   // → error code
creep.heal(target)                      // → error code
creep.move(direction)                   // → error code
creep.moveByPath(path)                  // → error code
creep.moveTo(target, [opts])            // → error code
creep.notifyWhenAttacked(enabled)       // → error code
creep.pickup(target)                    // → error code
creep.pull(target)                      // → error code
creep.rangedAttack(target)              // → error code
creep.rangedHeal(target)                // → error code
creep.rangedMassAttack()                // → error code
creep.repair(target)                    // → error code
creep.reserveController(target)         // → error code
creep.say(message, [public])            // → error code
creep.signController(target, text)      // → error code
creep.suicide()                         // → error code
creep.transfer(target, resourceType, [amount]) // → error code
creep.upgradeController(target)         // → error code
creep.withdraw(target, resourceType, [amount]) // → error code
```

**Action Priority (rightmost wins):**
```
harvest → build → repair → upgradeController
move → moveTo → moveByPath → pull
transfer → drop
rangedAttack → rangedMassAttack → rangedHeal
attack
heal
claimController → attackController → reserveController → signController
```

---

## Power Creeps

### PowerCreep

Immortal hero units.

**Properties:**
```javascript
powerCreep.name           // string
powerCreep.id             // string
powerCreep.level          // number (0-25)
powerCreep.className      // 'operator' | 'commander' | 'executor'
powerCreep.powers         // object<PowerConstant, {level, cooldown}>
powerCreep.hits           // number
powerCreep.hitsMax        // number
powerCreep.store          // Store
powerCreep.ticksToLive    // number
powerCreep.spawning       // boolean
powerCreep.memory         // PowerCreepMemory
```

**Methods:**
```javascript
powerCreep.enableRoom(controller)       // → error code
powerCreep.spawn(powerSpawn)            // → error code
powerCreep.renew(target)                // → error code
powerCreep.upgrade(power)               // → error code
powerCreep.delete()                     // → error code (costs 1 GPL!)

// Movement/Action (similar to Creep)
powerCreep.move(direction)
powerCreep.moveTo(target, [opts])
powerCreep.attack(target)
powerCreep.rangedAttack(target)
powerCreep.heal(target)
powerCreep.rangedHeal(target)
powerCreep.usePower(power, target)      // → error code

// Operator powers
powerCreep.generateOps()                // → error code
powerCreep.operateSpawn(target)         // → error code
powerCreep.operateTower(target)         // → error code
powerCreep.operateStorage(target)       // → error code
powerCreep.operateLab(target)           // → error code
powerCreep.operateExtension(target)     // → error code
powerCreep.operateObserver(target)      // → error code
powerCreep.operateTerminal(target)      // → error code
powerCreep.operatePower(target)         // → error code
powerCreep.operateFactory(target)       // → error code
powerCreep.operateController(target)    // → error code
powerCreep.disruptSpawn(target)         // → error code
powerCreep.disruptTower(target)         // → error code
powerCreep.disruptSource(target)        // → error code
powerCreep.disruptTerminal(target)      // → error code
powerCreep.shield(target, [energy])     // → error code
powerCreep.regenSource(target)          // → error code
powerCreep.regenMineral(target)         // → error code
powerCreep.fortify(target)              // → error code
```

---

## Structures

### Structure (Base)

```javascript
structure.hits          // number
structure.hitsMax       // number
structure.id            // string
structure.my            // boolean
structure.owner         // {username} | null
structure.pos           // RoomPosition
structure.room          // Room | undefined
structure.structureType // STRUCTURE_* constant
structure.destroy()     // → error code
structure.notifyWhenAttacked(enabled) // → error code
```

### StructureSpawn

```javascript
spawn.name                    // string
spawn.spawning                // {name, body, ...} | null
spawn.store                   // Store (energy only)
spawn.spawning.name           // string
spawn.spawning.body           // array<BodyPartConstant>
spawn.spawning.needTime       // number
spawn.spawning.remainingTime  // number
spawn.spawning.directions     // array<direction>

spawn.spawnCreep(body, name, [opts])  // → error code | string (name)
spawn.recycleCreep(creep)             // → error code
spawn.renewCreep(creep)               // → error code
```

**Spawn Options:**
```javascript
{
  dryRun: false,           // boolean
  energyStructures: [],    // StructureSpawn/Extension[]
  directions: []           // direction[]
}
```

### StructureExtension

```javascript
extension.store  // Store (energy only)
```

### StructureRoad

```javascript
road.hits        // number (decays with use)
```

### StructureWall / StructureRampart

```javascript
wall.hits        // number (max 300M for walls, RCL-based for ramparts)
rampart.isPublic // boolean - allow others' creeps?
rampart.setPublic(isPublic)  // → undefined
```

### StructureController

```javascript
controller.level            // number (0-8)
controller.progress         // number
controller.progressTotal    // number
controller.ticksToDowngrade // number
controller.upgradeBlocked   // number (ticks until can upgrade)
controller.safeMode         // number (ticks remaining) | undefined
controller.safeModeAvailable // number
controller.safeModeCooldown // number
controller.owner            // {username} | null
controller.my               // boolean
controller.reservation      // {username, ticksToEnd} | null

controller.activateSafeMode()        // → error code
controller.unclaim()                 // → error code
```

### StructureLink

```javascript
link.store           // Store (energy only, 800 capacity)
link.cooldown        // number
link.transfer(target, amount)  // → error code
```

### StructureStorage

```javascript
storage.store        // Store (1M capacity)
```

### StructureTower

```javascript
tower.store          // Store (energy only, 1000 capacity)
tower.attack(target)     // → error code (600 damage at range 5)
tower.heal(target)       // → error code (400 heal)
tower.repair(target)     // → error code (800 repair)
```

### StructureObserver

```javascript
observer.observeRoom(roomName)  // → error code
```

### StructurePowerSpawn

```javascript
powerSpawn.store              // Store (energy 5000, power 100)
powerSpawn.processPower()     // → error code (1 power + 50 energy → GPL)
```

### StructureExtractor

```javascript
extractor.cooldown    // number
```

### StructureLab

```javascript
lab.store             // Store (mineral 3000, energy 2000)
lab.mineralType       // ResourceConstant | null
lab.mineralAmount     // number
lab.energy            // number
lab.runReaction(lab1, lab2)  // → error code
lab.boostCreep(creep, bodyPartsCount) // → error code
lab.unboostCreep(creep)        // → error code
lab.reverseReaction(lab1, lab2) // → error code
```

### StructureTerminal

```javascript
terminal.store                // Store (300K capacity)
terminal.cooldown             // number
terminal.send(resourceType, amount, destination, [description]) // → error code
terminal.deal(orderId, amount, [roomName])  // → error code (market)
```

### StructureNuker

```javascript
nuker.store                   // Store (energy 300K, ghodium 5K)
nuker.cooldown                // number
nuker.launchNuke(pos)         // → error code
```

### StructureFactory

```javascript
factory.store                 // Store (50K capacity)
factory.level                 // number (0 = any level commodities)
factory.produce(resourceType) // → error code
```

### StructurePowerBank

```javascript
powerBank.power               // number (500-5000)
powerBank.hits                // number (2M max)
powerBank.ticksToDecay        // number
```

### StructureContainer

```javascript
container.store               // Store (2K capacity)
container.ticksToDecay        // number
```

### StructureInvaderCore

```javascript
invaderCore.level             // number (1-5)
invaderCore.ticksToDeploy     // number
```

### StructurePortal

```javascript
portal.destination            // {shard, roomName, x, y}
portal.ticksToDecay           // number
```

---

## Store

Universal resource storage interface.

```javascript
store[RESOURCE_ENERGY]        // number (shortcut)
store.getUsedCapacity([resourceType])  // → number
store.getFreeCapacity([resourceType])  // → number
store.getCapacity([resourceType])      // → number
```

---

## ConstructionSite

```javascript
site.id                 // string
site.my                 // boolean
site.owner              // {username}
site.progress           // number
site.progressTotal      // number
site.structureType      // STRUCTURE_* constant
site.pos                // RoomPosition
site.room               // Room | undefined
site.remove()           // → error code
```

---

## Flag

```javascript
flag.name               // string
flag.color              // COLOR_* constant
flag.secondaryColor     // COLOR_* constant
flag.pos                // RoomPosition
flag.room               // Room | undefined
flag.memory             // FlagMemory
flag.remove()           // → undefined
flag.setPosition(pos)   // → undefined
flag.setColor(color, secondaryColor)  // → undefined
```

---

## Resources & Minerals

### Source

```javascript
source.energy           // number
source.energyCapacity   // number
source.ticksToRegeneration // number
```

### Mineral

```javascript
mineral.mineralType     // ResourceConstant (H,O,U,L,K,Z,X,G)
mineral.mineralAmount   // number
mineral.ticksToRegeneration // number
mineral.density         // number (1-4)
```

### Deposit

```javascript
deposit.depositType     // ResourceConstant (metal,silicon,biomass,mist)
deposit.lastCooldown    // number
deposit.ticksToDecay    // number
```

---

## Constants

### Error Codes
```javascript
OK: 0
ERR_NOT_OWNER: -1
ERR_NO_PATH: -2
ERR_NAME_EXISTS: -3
ERR_BUSY: -4
ERR_NOT_FOUND: -5
ERR_NOT_ENOUGH_ENERGY: -6
ERR_NOT_ENOUGH_RESOURCES: -6
ERR_INVALID_TARGET: -7
ERR_FULL: -8
ERR_NOT_IN_RANGE: -9
ERR_INVALID_ARGS: -10
ERR_TIRED: -11
ERR_NO_BODYPART: -12
ERR_NOT_ENOUGH_EXTENSIONS: -6
ERR_RCL_NOT_ENOUGH: -14
ERR_GCL_NOT_ENOUGH: -15
ERR_ACCESS_DENIED: -16
```

### Body Parts
```javascript
MOVE, WORK, CARRY, ATTACK, RANGED_ATTACK, TOUGH, HEAL, CLAIM
```

### Resources
```javascript
RESOURCE_ENERGY, RESOURCE_POWER
RESOURCE_HYDROGEN, RESOURCE_OXYGEN, RESOURCE_UTRIUM, RESOURCE_LEMERGIUM,
RESOURCE_KEANIUM, RESOURCE_ZYNTHIUM, RESOURCE_CATALYST, RESOURCE_GHODIUM
RESOURCE_HYDROXIDE, RESOURCE_ZYNTHIUM_KEANITE, RESOURCE_UTRIUM_LEMERGITE
RESOURCE_UTRIUM_HYDRIDE, RESOURCE_UTRIUM_OXIDE, RESOURCE_KEANIUM_HYDRIDE, ...
RESOURCE_OPS
RESOURCE_SILICON, RESOURCE_METAL, RESOURCE_BIOMASS, RESOURCE_MIST
// ... all commodity resources
```

### Structure Types
```javascript
STRUCTURE_SPAWN, STRUCTURE_EXTENSION, STRUCTURE_ROAD, STRUCTURE_WALL,
STRUCTURE_RAMPART, STRUCTURE_KEEPER_LAIR, STRUCTURE_PORTAL,
STRUCTURE_CONTROLLER, STRUCTURE_LINK, STRUCTURE_STORAGE, STRUCTURE_TOWER,
STRUCTURE_OBSERVER, STRUCTURE_POWER_BANK, STRUCTURE_POWER_SPAWN,
STRUCTURE_EXTRACTOR, STRUCTURE_LAB, STRUCTURE_TERMINAL, STRUCTURE_CONTAINER,
STRUCTURE_NUKER, STRUCTURE_FACTORY, STRUCTURE_INVADER_CORE,
STRUCTURE_TERMINAL_NODE
```

### Power Constants
```javascript
PWR_GENERATE_OPS, PWR_OPERATE_SPAWN, PWR_OPERATE_TOWER, PWR_OPERATE_STORAGE,
PWR_OPERATE_LAB, PWR_OPERATE_EXTENSION, PWR_OPERATE_OBSERVER, PWR_OPERATE_TERMINAL,
PWR_DISRUPT_SPAWN, PWR_DISRUPT_TOWER, PWR_DISRUPT_SOURCE, PWR_SHIELD,
PWR_REGEN_SOURCE, PWR_REGEN_MINERAL, PWR_DISRUPT_TERMINAL, PWR_OPERATE_POWER,
PWR_FORTIFY, PWR_OPERATE_CONTROLLER, PWR_OPERATE_FACTORY
```

---

## Events

Room event log (access via `room.getEventLog()`):
```javascript
EVENT_ATTACK, EVENT_OBJECT_DESTROYED, EVENT_ATTACK_CONTROLLER, EVENT_BUILD,
EVENT_HARVEST, EVENT_HEAL, EVENT_REPAIR, EVENT_RESERVE_CONTROLLER,
EVENT_UPGRADE_CONTROLLER, EVENT_EXIT, EVENT_POWER, EVENT_TRANSFER

EVENT_ATTACK_TYPE_MELEE, EVENT_ATTACK_TYPE_RANGED, EVENT_ATTACK_TYPE_RANGED_MASS,
EVENT_ATTACK_TYPE_DISMANTLE, EVENT_ATTACK_TYPE_HIT_BACK, EVENT_ATTACK_TYPE_NUKE
EVENT_HEAL_TYPE_MELEE, EVENT_HEAL_TYPE_RANGED
```