# Screeps Scripting Guide

Complete guide to writing, organizing, and optimizing your Screeps AI code.

---

## Scripting Basics

### How It Works

- Write JavaScript in the in-game editor (or external tools)
- Scripts execute **every game tick** in a loop
- Tick duration varies based on server load
- Commands are queued and executed **after** all players' scripts run
- **CPU limit**: Your script execution time is limited per tick (20-300 CPU based on GCL)
- **Simulation Room**: Unlimited CPU for testing

### Main Loop

```javascript
// main.js - entry point
module.exports.loop = function () {
    // Your game logic here
    for (const name in Game.creeps) {
        const creep = Game.creeps[name];
        // creep logic
    }
};
```

### Game Loop Phases

1. **Tick Start**: Game state is frozen (all object properties fixed)
2. **Script Execution**: Your `main` runs, queues commands
3. **Tick End**: Commands execute simultaneously, conflicts resolved by priority

```javascript
// Example: move then attack in same tick
creep.moveTo(target);  // Queued
creep.attack(target);  // Queued - attack runs from OLD position!
// Position updates next tick
```

---

## Global Objects

### Game Object

Access all game state through `Game`:

```javascript
// Access creeps
for (const name in Game.creeps) {
    Game.creeps[name].moveTo(target);
}

// Access spawns
Game.spawns['Spawn1'].spawnCreep(body, 'Creep1');

// Access rooms
if (Game.rooms['W1N1']) {
    console.log('Room visible');
}
```

**Important**: `Game` is recreated every tick. Changes to it don't persist.

### Memory Object

Persistent storage (2MB limit, JSON):

```javascript
// Global memory
Memory.someData = { foo: 'bar' };

// Creep-specific memory (auto-linked)
Game.creeps.John.memory.role = 'harvester';
console.log(Memory.creeps.John.role); // 'harvester'

// Storing object references - USE IDs!
// WRONG:
creep.memory.source = creep.pos.findClosestByRange(FIND_SOURCES);

// CORRECT:
creep.memory.sourceId = creep.pos.findClosestByRange(FIND_SOURCES).id;
// Later:
const source = Game.getObjectById(creep.memory.sourceId);
```

### RawMemory

Low-level memory control:

```javascript
// Custom serializer
const raw = RawMemory.get();  // string
const mem = JSON.parse(raw);
// ... modify ...
RawMemory.set(JSON.stringify(mem));

// Memory segments (async, 100KB each, max 10 active)
RawMemory.setActiveSegments([0, 3]);
// Next tick:
console.log(RawMemory.segments[0]);
RawMemory.segments[3] = '{"data": "value"}'; // Auto-saved
```

---

## Modules

### Basic Modules

Node.js-style `require`/`module.exports`:

```javascript
// scout.js
module.exports = {
    run(creep) {
        creep.moveTo(...);
    }
};

// main.js
const scout = require('scout');

module.exports.loop = function () {
    for (const name in Game.creeps) {
        scout.run(Game.creeps[name]);
    }
};
```

### Built-in Modules

```javascript
const _ = require('lodash');

const harvesters = _.filter(Game.creeps, {
    memory: { role: 'harvester' }
});
```

### Binary Modules (WebAssembly)

Compile C/C++/Rust to `.wasm` and run in Screeps:

```javascript
// Upload as binary module type in editor
const bytecode = require('addTwo');  // ArrayBuffer

const wasmModule = new WebAssembly.Module(bytecode);
const imports = {
    env: {
        memoryBase: 0,
        tableBase: 0,
        memory: new WebAssembly.Memory({ initial: 256 }),
        table: new WebAssembly.Table({ initial: 0, element: 'anyfunc' })
    }
};
const instance = new WebAssembly.Instance(wasmModule, imports);
console.log(instance.exports.addTwo(2, 3)); // 5
```

---

## Code Architecture Patterns

### Role-Based Creeps

```javascript
// roles/harvester.js
module.exports = {
    run(creep) {
        if (creep.store.getFreeCapacity() > 0) {
            const source = creep.pos.findClosestByRange(FIND_SOURCES);
            if (creep.harvest(source) == ERR_NOT_IN_RANGE) {
                creep.moveTo(source);
            }
        } else {
            const target = creep.pos.findClosestByRange(FIND_STRUCTURES, {
                filter: s => (s.structureType == STRUCTURE_EXTENSION || s.structureType == STRUCTURE_SPAWN) && s.store.getFreeCapacity(RESOURCE_ENERGY) > 0
            });
            if (target) {
                if (creep.transfer(target, RESOURCE_ENERGY) == ERR_NOT_IN_RANGE) {
                    creep.moveTo(target);
                }
            }
        }
    }
};

// main.js
const roleHarvester = require('roles.harvester');

module.exports.loop = function () {
    for (const name in Game.creeps) {
        const creep = Game.creeps[name];
        if (creep.memory.role == 'harvester') {
            roleHarvester.run(creep);
        }
    }
};
```

### Prototype Extensions

Add methods to game object prototypes:

```javascript
// prototypes/creep.js
if (!Creep.prototype._moveTo) {
    Creep.prototype._moveTo = Creep.prototype.moveTo;
    Creep.prototype.moveTo = function (...args) {
        const startCpu = Game.cpu.getUsed();
        const ret = this._moveTo.apply(this, args);
        this.memory.moveCpu = (this.memory.moveCpu || 0) + Game.cpu.getUsed() - startCpu;
        return ret;
    };
}

// Custom properties with caching
Object.defineProperty(Creep.prototype, 'isFull', {
    get: function () {
        if (this._isFull === undefined) {
            this._isFull = _.sum(this.store) >= this.store.getCapacity();
        }
        return this._isFull;
    },
    enumerable: false,
    configurable: true
});

// Usage
if (creep.isFull) { ... }
creep.moveTo(target); // Auto-tracks CPU
```

### Room Intelligence

```javascript
// room.intel.js
Object.defineProperty(Room.prototype, 'sources', {
    get: function () {
        if (!this._sources) {
            if (!this.memory.sourceIds) {
                this.memory.sourceIds = this.find(FIND_SOURCES).map(s => s.id);
            }
            this._sources = this.memory.sourceIds.map(id => Game.getObjectById(id));
        }
        return this._sources;
    },
    enumerable: false,
    configurable: true
});

// Usage
const sources = room.sources; // Cached, persists across ticks
```

---

## Performance Optimization

### CPU Management

```javascript
// Track CPU usage
const startCpu = Game.cpu.getUsed();
// ... expensive operation ...
const used = Game.cpu.getUsed() - startCpu;

// Bucket management
if (Game.cpu.bucket > 5000) {
    // Run expensive pathfinding
    const path = PathFinder.search(...);
} else {
    // Use cached paths
}

// Halt if critical
if (Game.cpu.getUsed() > Game.cpu.tickLimit * 0.9) {
    Game.cpu.halt(); // Reset VM, lose globals
}
```

### Caching Strategies

**Global Cache** (per-tick, resets on global reset):
```javascript
function getExpensiveData() {
    if (!global.expensiveCache) {
        global.expensiveCache = computeExpensiveData();
    }
    return global.expensiveCache;
}
```

**Memory Cache** (persistent, but costs CPU to parse):
```javascript
// Store IDs, not objects!
room.memory.sourceIds = room.find(FIND_SOURCES).map(s => s.id);
// Retrieve:
const sources = room.memory.sourceIds.map(id => Game.getObjectById(id));
```

**CostMatrix Caching**:
```javascript
function getCostMatrix(roomName) {
    if (!global.costMatrices) global.costMatrices = {};
    if (!global.costMatrices[roomName]) {
        const room = Game.rooms[roomName];
        const matrix = new PathFinder.CostMatrix();
        // ... fill matrix ...
        global.costMatrices[roomName] = matrix;
    }
    return global.costMatrices[roomName];
}
```

### Pathfinding Optimization

```javascript
// Reuse paths
creep.memory.path = PathFinder.search(creep.pos, target.pos, {
    roomCallback: getCostMatrix,
    maxOps: 1000
}).path;

// Follow path
if (creep.memory.path && creep.memory.path.length) {
    const nextPos = creep.memory.path[0];
    if (creep.pos.isEqualTo(nextPos)) {
        creep.memory.path.shift();
    } else {
        creep.move(creep.pos.getDirectionTo(nextPos));
    }
}
```

---

## Debugging

### Console Logging

```javascript
console.log('Simple message');
console.log('Creep:', creep);  // Expandable in browser console
console.log(`CPU used: ${Game.cpu.getUsed()}`);

// Error handling
const result = creep.moveTo(target);
if (result != OK) {
    console.log(`${creep} moveTo failed: ${result}`);
}
```

### Breakpoints (Simulation Only)

```javascript
if (result != OK) {
    debugger;  // Pauses in browser dev tools
}
```

### Memory Inspector

Add watches in the Memory UI panel for real-time tracking.

### Visual Debugging

```javascript
// Room visuals
room.visual.line(creep.pos, target.pos, { color: '#ff0000' });
room.visual.text(`Role: ${creep.memory.role}`, creep.pos, { color: '#ffffff' });

// Map visuals (global)
Game.map.visual.line(creep.pos, target.pos, { color: '#00ff00' });
```

---

## External Tools

### Grunt Deployment

```bash
npm install grunt grunt-screeps grunt-contrib-copy grunt-contrib-clean
```

```javascript
// Gruntfile.js
module.exports = function(grunt) {
    require('./screeps.json'); // credentials
    grunt.loadNpmTasks('grunt-screeps');
    grunt.loadNpmTasks('grunt-contrib-copy');
    grunt.loadNpmTasks('grunt-contrib-clean');

    grunt.initConfig({
        screeps: {
            options: { email, password, branch: 'default' },
            dist: { src: ['dist/*.js'] }
        },
        copy: {
            screeps: {
                files: [{ expand: true, cwd: 'src/', src: '**', dest: 'dist/',
                    rename: (dest, src) => dest + src.replace(/\//g, '_') }]
            }
        },
        clean: { dist: ['dist'] }
    });

    grunt.registerTask('default', ['clean', 'copy:screeps', 'screeps']);
};
```

### TypeScript

```bash
npm install screeps-typescript-starter typed-screeps
```

### VS Code Setup

```json
// .vscode/settings.json
{
    "typescript.preferences.importModuleSpecifier": "non-relative",
    "editor.formatOnSave": true
}
```

---

## Advanced Patterns

### State Machines

```javascript
const STATES = { HARVEST: 'harvest', DELIVER: 'deliver', BUILD: 'build' };

function runCreep(creep) {
    switch (creep.memory.state) {
        case STATES.HARVEST:
            if (creep.store.getFreeCapacity() == 0) {
                creep.memory.state = STATES.DELIVER;
            } else {
                harvest(creep);
            }
            break;
        case STATES.DELIVER:
            if (creep.store[RESOURCE_ENERGY] == 0) {
                creep.memory.state = STATES.HARVEST;
            } else {
                deliver(creep);
            }
            break;
    }
}
```

### Task Queue

```javascript
// tasks.js
global.TaskQueue = global.TaskQueue || [];

function addTask(task) {
    global.TaskQueue.push({ ...task, created: Game.time });
}

function processTasks() {
    for (let i = global.TaskQueue.length - 1; i >= 0; i--) {
        const task = global.TaskQueue[i];
        const creep = Game.creeps[task.creep];
        if (!creep || task.fn(creep) === true) {
            global.TaskQueue.splice(i, 1); // Complete
        }
    }
}
```

### Multi-Room Coordination

```javascript
// InterShardMemory for cross-shard comms
InterShardMemory.setLocal(JSON.stringify({
    rooms: { 'W1N1': { needEnergy: true } }
}));

// Other shard:
const data = JSON.parse(InterShardMemory.getRemote('shard0'));
if (data.rooms['W1N1']?.needEnergy) {
    // Send hauler
}
```

---

## Testing

### Public Test Realm (PTR)

- Separate server, world copied weekly
- `https://screeps.com/ptr/`
- Build costs 1 energy, controller upgrade 1000 energy
- Free CPU subscription (reactivate weekly)

```bash
# Deploy to PTR
grunt screeps --ptr=true
# Or
npm install screeps@ptr  # Local PTR server
```

### Simulation Room

- Browser-based, unlimited CPU
- `https://screeps.com/a/#!/sim`
- Good for algorithm testing

### Private Server

```bash
# Local development server
npm install screeps
npx screeps init
npx screeps start
```

---

## Common Pitfalls

| Pitfall | Solution |
|---------|----------|
| Storing Game objects in Memory | Store `.id`, use `Game.getObjectById()` |
| Forgetting `module.exports.loop` | Must export loop function |
| Blocking on async operations | All APIs are synchronous |
| Exceeding CPU limit | Profile with `Game.cpu.getUsed()`, use bucket |
| Global reset losing cache | Rebuild cache, use Memory for persistence |
| Pathfinding too expensive | Cache CostMatrix, limit `maxOps`, reuse paths |
| Memory parse overhead | Keep Memory small, use RawMemory for large data |
| Creep name conflicts | Use unique names or auto-generate |

---

## Resources

- **API Reference**: `api.md`
- **Gameplay Guide**: `gameplay.md`
- **Official Tutorial**: `https://screeps.com/a/#!/sim/tutorial`
- **Discord**: `http://chat.screeps.com`
- **GitHub Examples**: `https://github.com/search?q=screeps`
- **Documentation**: `https://docs.screeps.com/`