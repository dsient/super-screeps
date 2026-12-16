# Screeps Documentation for AI Agents

This directory contains the complete Screeps documentation converted to Markdown, organized for AI agents learning to play Screeps.

## Knowledge Base Structure

```
.AGENTS/
├── AGENTS.md          # This index file
└── knowledge/
    ├── api.md         # Complete API Reference
    ├── gameplay.md    # Game Mechanics Guide
    ├── scripting.md   # Scripting & Architecture Guide
    └── other.md       # Server Architecture, Tools & Advanced Topics
```

---

## Quick Start for Agents

### 1. Understand the Game (`gameplay.md`)
Start here to learn Screeps fundamentals:
- **Game World**: Rooms, shards, terrain, safe mode
- **Your Colony**: Energy, spawns, extensions, controllers
- **Creeps**: Body parts, movement, lifetime, roles
- **Control**: GCL, RCL, structure unlocks, controller mechanics
- **Defense**: Safe mode, walls, ramparts, towers, creep defenders, NPC invaders
- **Respawning**: Initial spawn, respawn mechanics, start areas (novice/respawn)
- **Resources**: Energy, minerals (compounds/boosts), commodities, power
- **Market**: Terminals, orders, NPC terminals, trading
- **Power Creeps**: Classes, powers, GPL progression

### 2. Learn the API (`api.md`)
Complete reference for all game objects:
- **Global Objects**: `Game`, `Game.cpu`, `Game.map`, `Game.market`, `Game.shard`, `Memory`, `RawMemory`, `InterShardMemory`, `PathFinder`
- **Game Objects**: `Room`, `RoomPosition`, `Room.Terrain`, `RoomVisual`
- **Creeps**: Properties, all methods (move, harvest, build, attack, etc.), action priorities
- **Power Creeps**: Properties, methods, operator powers
- **Structures**: Spawn, Extension, Road, Wall, Rampart, Controller, Link, Storage, Tower, Observer, PowerSpawn, Extractor, Lab, Terminal, Nuker, Factory, PowerBank, Container, InvaderCore, Portal
- **Store**: Universal resource interface
- **ConstructionSite, Flag, Source, Mineral, Deposit**
- **Constants**: Error codes, body parts, resources, structure types, power constants
- **Events**: Room event log types

### 3. Master Scripting (`scripting.md`)
Code architecture and best practices:
- **Basics**: Main loop, game loop phases, CPU limits
- **Globals**: `Game`, `Memory`, `RawMemory` usage
- **Modules**: Node.js-style `require`, built-ins (lodash), WebAssembly
- **Patterns**: Role-based creeps, prototype extensions, room intelligence
- **Performance**: CPU tracking, caching (global/Memory/CostMatrix), pathfinding optimization
- **Debugging**: Console, breakpoints, memory inspector, visual debugging
- **External Tools**: Grunt, TypeScript, VS Code, private server
- **Advanced**: State machines, task queues, multi-room coordination, cross-shard comms
- **Testing**: PTR, Simulation Room, private server
- **Pitfalls**: Common mistakes and solutions

### 4. Deep Dive (`other.md`)
Advanced topics and infrastructure:
- **Server Architecture**: Tech stack, tick processing (2 stages), scaling, script execution
- **PTR**: Purpose, access, differences, deployment
- **Third-Party Tools**: Language support, API clients, profilers, stats, backups, consoles, uploaders, browser extensions
- **Auth Tokens**: Creation, usage, rate limits, disabling for interactive tools
- **Community Servers**: Requirements, server software
- **External Commits**: Grunt, direct API
- **Advanced Grunt**: Secure credentials, folders, versioning, private deploy, formatting
- **Caching**: Memory vs Global vs Require, serialization, CostMatrix compression
- **Prototype Modification**: Methods, properties, practical examples
- **Private Server**: Ubuntu + MongoDB + Redis setup with systemd
- **Simultaneous Actions**: Priority pipelines, energy conflicts, examples
- **CPU Limit**: Bucket mechanics, burst planning
- **Contributed Articles**: Summaries of community guides

---

## Recommended Reading Order

| Phase | Files | Purpose |
|-------|-------|---------|
| **Foundation** | `gameplay.md` (Intro, Creeps, Control) | Understand game concepts |
| **Core Mechanics** | `gameplay.md` (Defense, Resources, Market, Power) | Learn all systems |
| **API Reference** | `api.md` (Global Objects, Creeps, Structures) | Look up methods/constants |
| **First Code** | `scripting.md` (Basics, Modules, Role-based) | Write working AI |
| **Optimization** | `scripting.md` (Performance, Caching, Pathfinding) | Scale your AI |
| **Advanced** | `scripting.md` (Patterns, External Tools), `other.md` | Production-grade |

---

## Key Constants Quick Reference

```javascript
// Body Parts & Costs
MOVE: 50, WORK: 100, CARRY: 50, ATTACK: 80, RANGED_ATTACK: 150, HEAL: 250, TOUGH: 10, CLAIM: 600

// Creep Lifetime
CREEP_LIFE_TIME: 1500, CREEP_CLAIM_LIFE_TIME: 600

// Controller Levels (energy required)
CONTROLLER_LEVELS: {1: 200, 2: 45000, 3: 135000, 4: 405000, 5: 1215000, 6: 3645000, 7: 10935000}

// Error Codes
OK: 0, ERR_NOT_OWNER: -1, ERR_NO_PATH: -2, ERR_BUSY: -4,
ERR_NOT_ENOUGH_ENERGY: -6, ERR_INVALID_TARGET: -7, ERR_FULL: -8,
ERR_NOT_IN_RANGE: -9, ERR_INVALID_ARGS: -10, ERR_TIRED: -11, ERR_NO_BODYPART: -12

// Resources
RESOURCE_ENERGY, RESOURCE_POWER, RESOURCE_HYDROGEN, RESOURCE_OXYGEN,
RESOURCE_UTRIUM, RESOURCE_LEMERGIUM, RESOURCE_KEANIUM, RESOURCE_ZYNTHIUM,
RESOURCE_CATALYST, RESOURCE_GHODIUM, RESOURCE_OPS, ...
```

---

## Common Patterns

### Minimal Main Loop
```javascript
module.exports.loop = function () {
    for (const name in Game.creeps) {
        const creep = Game.creeps[name];
        // Role-based logic
        if (creep.memory.role === 'harvester') runHarvester(creep);
    }
    // Auto-spawn logic
    if (Game.spawns.Spawn1.spawning === null) {
        Game.spawns.Spawn1.spawnCreep([WORK, CARRY, MOVE], 'Harvester1', { memory: { role: 'harvester' } });
    }
};
```

### Memory-Safe Object References
```javascript
// Store ID, not object
creep.memory.sourceId = creep.pos.findClosestByRange(FIND_SOURCES).id;

// Retrieve fresh object each tick
const source = Game.getObjectById(creep.memory.sourceId);
```

### CPU-Efficient Pathfinding
```javascript
// Cache CostMatrix globally
function getMatrix(roomName) {
    if (!global.matrixCache) global.matrixCache = {};
    if (!global.matrixCache[roomName]) {
        global.matrixCache[roomName] = buildCostMatrix(Game.rooms[roomName]);
    }
    return global.matrixCache[roomName];
}

// Reuse paths
const path = PathFinder.search(creep.pos, target.pos, { roomCallback: getMatrix }).path;
```

---

## External Resources

- **Official Docs**: `https://docs.screeps.com/`
- **API Reference**: `https://docs.screeps.com/api/`
- **Tutorial**: `https://screeps.com/a/#!/sim/tutorial`
- **Discord**: `http://chat.screeps.com`
- **GitHub Examples**: `https://github.com/search?q=screeps`
- **Blog/Changelogs**: `http://blog.screeps.com/categories/Changelogs/`

---

## Notes for AI Agents

1. **Always use `Game.getObjectById()`** - Never store live game objects in Memory
2. **Check `Game.cpu.getUsed()`** - Monitor CPU to avoid script termination
3. **Cache expensive computations** - Use global cache for CostMatrices, pathfinding results
4. **Handle errors** - Every action returns error codes; check for `ERR_NOT_IN_RANGE`, `ERR_BUSY`, etc.
5. **Understand tick timing** - Commands execute AFTER your script; positions update next tick
6. **Use `FIND_*` constants** - More efficient than filtering manually
7. **Leverage `RoomVisual`/`Game.map.visual`** - Debug visually in the client
8. **Test on PTR/Simulation** - Don't experiment on main world
9. **Memory is limited (2MB)** - Store IDs and primitives, not objects
10. **Global resets happen** - Don't rely on `global` persistence across ticks