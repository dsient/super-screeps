# Screeps - Other Topics

Additional documentation covering server architecture, tools, and advanced topics.

---

## Server-Side Architecture

### Technology Stack
- **Runtime**: Node.js 8.9.3
- **Database**: MongoDB 3 (WiredTiger storage engine)
- **Cache/Queue**: Redis 3
- **Code**: ~20k lines server-side JavaScript
- **Infrastructure**: 40 quad-core dedicated servers (160 cores total) on OVH
- **DB per shard**: 24-core, 128GB RAM, handles 30K updates/sec

### Tick Processing

Each tick has two stages:

**Stage 1: Player Script Calculation**
- All active players queued in Redis
- Runtime servers pull tasks, fetch DB data, execute `vm.runInContext()`
- Commands collected per game object
- Player contexts cached in forked processes
- Code caching (V8 code caching) speeds up recompilation
- Timeout: fork terminated if exceeded (contexts recreated)

**Stage 2: Command Processing**
- All active commands queued by room
- Runtime servers process room commands in parallel
- 1 room = 1 core (no race conditions)
- Bulk DB writes after stage completes

### Scaling
- **DB scaling**: More CPU cores for WiredTiger or add shards (separate DBs)
- **Compute scaling**: Add runtime servers (auto-join Redis queues in ~1 min)

### Script Execution Environment
- Node.js `vm` module with `runInContext`
- Separate fork per runtime instance (no parent access)
- Pre-fetch required DB data before execution
- Contexts persisted for `global` and `require` cache reuse

---

## Public Test Realm (PTR)

### Purpose
1. Test upcoming features/changes
2. Safe multi-room script testing

### Access
- **Web**: `https://screeps.com/ptr/`
- **API**: `http://docs-ptr.screeps.com/api/`

### Behavior
- World data copied from main server **every Monday 0:00 UTC**
- Old PTR data **wiped** (including scripts!)
- **Don't use for code storage**
- New accounts blocked; existing accounts copied
- CPU subscription deactivated by default (activate on order page)

### Differences from Main
- Construction costs **1 energy**
- Controller upgrade costs **1000 energy**
- Fast infrastructure building for testing

### Deployment
```bash
# Grunt
grunt screeps --ptr=true

# Local PTR server
npm install screeps@ptr
```

---

## Third-Party Tools

⚠️ **Caution**: Never share passwords. Unofficial APIs may break. Use at own risk.

### Language Support
| Language | Tools |
|----------|-------|
| **TypeScript** | `screeps-typescript-starter`, `typed-screeps` |
| **Python** | `screeps-starter-python` |
| **Rust** | `screeps-starter-rust` (alpha) |
| **Kotlin** | `screeps-kotlin`, `screeps-kotlin-starter`, `screeps-kotlin-types` |

### API Clients
- Python: `github.com/screepers/python-screeps`
- Node.js: `github.com/screepers/node-screeps-api`

### Profilers
- `gdborton/screeps-profiler` - Function wrapper profiler

### Programming Tools
- `closure-compiler-externs` - Closure Compiler externs
- `ScreepsAutocomplete` - IDE autocomplete data
- `screeps-server-mockup` - Private server for unit tests

### Notifications
- `screeps_notify` - In-game → external (SMS, HTTP)

### Statistics
- **ScreepsPlus Grafana** - Hosted Grafana (agent-based)
- `screeps-stats` - Elasticsearch + Kibana (self-hosted)
- `screeps-grafana` - Original Grafana setup (self-hosted)
- `screeps-ConsoleStats` - No external service needed

### Backups
- `screeps-backup` - Memory/segment backup/restore

### Consoles
- `screeps_console` - Interactive Python console

### Uploaders
- `grunt-screeps` - Official Grunt plugin
- `gulp-screeps` - Gulp plugin

### Web Client Extensions (Tampermonkey/Greasemonkey)
- **Alliance Overlay** - League of Automated Nations map data
- **Room Claim Assistant** - Color-code rooms by owner/mineral/sources
- **Visible Room Tracker** - Track visible room in memory
- **ScreepsSC** - Chrome extension (market history, battle radar, leaderboard)

---

## Authentication Tokens

For external tools using undocumented HTTP endpoints.

### Creating Tokens
- Account Settings → Auth Tokens
- **Full access** = same as login credentials
- **Scoped access** = specific endpoints/websockets/memory segments

### Usage
```http
# Header
X-Token: 3bdd1da7-3002-4aaa-be91-330562f54093

# Or query param
GET https://screeps.com/api/user/name?_token=xxx
```

### Rate Limiting
- **Global**: 120 requests/minute
- **Per-endpoint limits** (examples):
  - `GET /api/game/room-terrain`: 360/hour
  - `POST /api/user/code`: 240/day
  - `GET /api/user/memory`: 1440/day
  - `POST /api/user/console`: 360/hour
  - Market endpoints: 60/hour

**Headers**:
```
X-RateLimit-Limit: 60
X-RateLimit-Remaining: 35
X-RateLimit-Reset: 1514539728
```

### Disable Rate Limiting (Human-Interactive Tools)
- User visits: `https://screeps.com/a/#!/account/auth-tokens/noratelimit?token=XXX`
- Clicks "Proceed" → 2 hours no rate limits
- Embed in iframe, listen for `screepsTokenSuccess` message

---

## Community Servers

Run your own Screeps world with custom mods.

### Requirements for Listing
- Server version 4.0.0+
- Stable uptime (7 days)
- Use `config.backend.welcomeText` for customization info
- Email `contact@screeps.com` to be listed

### Server Software
- Open source: `github.com/screeps/screeps`
- Steam client includes launcher
- Flexible mod system (custom mechanics, graphics, behavior)

---

## Committing Scripts Externally

### Grunt (Official)
```bash
npm install grunt-screeps
```

```javascript
// Gruntfile.js
module.exports = function(grunt) {
    grunt.loadNpmTasks('grunt-screeps');
    grunt.initConfig({
        screeps: {
            options: {
                email: 'your@email.com',
                token: 'auth-token',  // From account settings
                branch: 'default',
                // server: 'season'  // For seasonal
            },
            dist: { src: ['dist/*.js'] }
        }
    });
};
grunt screeps
```

### Direct API
```javascript
const https = require('https');

const data = {
    branch: 'default',
    modules: {
        main: 'require("hello");',
        hello: 'console.log("Hello World!");'
    }
};

const req = https.request({
    hostname: 'screeps.com',
    port: 443,
    path: '/api/user/code',
    method: 'POST',
    auth: 'email:password',  // Or use token
    headers: { 'Content-Type': 'application/json; charset=utf-8' }
});

req.write(JSON.stringify(data));
req.end();
```

---

## Advanced Grunt Usage

### Secure Credentials
```javascript
// .screeps.json (gitignored)
{ "email": "...", "password": "...", "branch": "default", "ptr": false }

// Gruntfile.js
const config = require('./.screeps.json');
var branch = grunt.option('branch') || config.branch;
var email = grunt.option('email') || config.email;
// ...
```

### Folder Support (Flattening)
```javascript
copy: {
    screeps: {
        files: [{
            expand: true, cwd: 'src/', src: '**', dest: 'dist/',
            rename: (dest, src) => dest + src.replace(/\//g, '_')
        }]
    }
}
// src/lib/creep.js → dist/lib_creep.js
// require('lib_creep')
```

### Auto-Versioning
```javascript
file_append: {
    versioning: {
        files: [{ append: "\nglobal.SCRIPT_VERSION = " + Date.now() + "\n", input: 'dist/version.js' }]
    }
}
// In code: require('version'); if (Memory.VERSION != SCRIPT_VERSION) ...
```

### Private Server Deploy
```javascript
// Via Steam client (rsync)
rsync: { private: { options: { src: './dist/', dest: private_directory } } }

// Via server mod (screepsmod-auth)
screeps: { options: { server: { host: 'your.host', port: 21025, http: true } } }
```

### Code Formatting
```bash
npm install grunt-jsbeautifier
```
```javascript
jsbeautifier: {
    modify: { src: ["src/**/*.js"], options: { config: '.jsbeautifyrc' } },
    verify: { src: ["src/**/*.js"], options: { mode: 'VERIFY_ONLY', config: '.jsbeautifyrc' } }
}
grunt pretty  # Format
grunt test    # Verify
```

### Full Example
See `contributed/advanced_grunt.md` for complete Gruntfile with all features.

---

## Caching Overview

### Memory (Persistent, 2MB)
- `JSON.parse` every tick on first access
- **Limit what you store** - parse cost scales with size
- Store IDs, not objects!

### Global (Per-Tick, Resets on Global Reset)
```javascript
// Module-level (runs once per global)
var mod = require('mod');

module.exports.loop = function() {
    mod.foo();  // Cached
};

// Function memoization
function expensive() {
    if (!global.expensiveCache) global.expensiveCache = compute();
    return global.expensiveCache;
}
```
- Resets frequently (global resets = expensive!)
- Good for: immutable data, stale-acceptable data
- Add TTL/version for invalidation

### Require Cache
- Tied to global cache
- Cleared simultaneously
- Global resets = require cache clear = performance hit

### Tips
- **Memory**: Be extremely selective (parse cost)
- **Strings over objects**: Serialize `RoomPosition` to string
- **Compress large data**: Use `lzstring` for CostMatrices
- **TTL in getter**: Adjust TTL based on visibility/needs
- **Cleanup**: Remove stale entries to prevent Memory bloat

---

## Modifying Prototypes

### Adding Methods
```javascript
Creep.prototype.sayHello = function() {
    this.say("Hello!");
};

// Override with original preservation
if (!Creep.prototype._suicide) {
    Creep.prototype._suicide = Creep.prototype.suicide;
    Creep.prototype.suicide = function() {
        console.log(`May ${this.name} rest in peace.`);
        return this._suicide();
    };
}

// Handle arguments properly (3 ways)
Creep.prototype.moveTo = function(...args) {  // ES6 rest params
    return this._moveTo.apply(this, args);
};
Creep.prototype.moveTo = function() {         // arguments object
    return this._moveTo.apply(this, arguments);
};
Creep.prototype.moveTo = function(a, b, c) {  // explicit (brittle)
    return this._moveTo(a, b, c);
}
```

### Practical Examples

**Auto-naming spawns:**
```javascript
if (!StructureSpawn.prototype._spawnCreep) {
    StructureSpawn.prototype._spawnCreep = StructureSpawn.prototype.spawnCreep;
    StructureSpawn.prototype.spawnCreep = function(body, opts = {}) {
        if (!Memory.creepNameCounter) Memory.creepNameCounter = 0;
        let name, dryRun;
        do {
            name = `c${Memory.creepNameCounter++}`;
            dryRun = this._spawnCreep(body, name, { ...opts, dryRun: true });
        } while (dryRun === ERR_NAME_EXISTS);
        return this._spawnCreep(body, name, opts);
    };
}
```

**Prevent observer override:**
```javascript
if (!StructureObserver.prototype._observeRoom) {
    StructureObserver.prototype._observeRoom = StructureObserver.prototype.observeRoom;
    StructureObserver.prototype.observeRoom = function(roomName) {
        if (this.observing) return ERR_BUSY;
        const ret = this._observeRoom(roomName);
        if (ret === OK) this.observing = roomName;
        return ret;
    };
}
```

### Custom Properties (Object.defineProperty)
```javascript
// Basic getter
Object.defineProperty(Room.prototype, 'sources', {
    get: function() { return this.find(FIND_SOURCES); },
    enumerable: false, configurable: true
});

// Local cache (per-tick)
Object.defineProperty(Room.prototype, 'sources', {
    get: function() {
        if (!this._sources) this._sources = this.find(FIND_SOURCES);
        return this._sources;
    },
    enumerable: false, configurable: true
});

// Memory cache (persistent)
Object.defineProperty(Room.prototype, 'sources', {
    get: function() {
        if (!this._sources) {
            if (!this.memory.sourceIds) {
                this.memory.sourceIds = this.find(FIND_SOURCES).map(s => s.id);
            }
            this._sources = this.memory.sourceIds.map(id => Game.getObjectById(id));
        }
        return this._sources;
    },
    set: function(val) {
        this.memory.sourceIds = val.map(s => s.id);
        this._sources = val;
    },
    enumerable: false, configurable: true
});

// Creep helper
Object.defineProperty(Creep.prototype, 'isFull', {
    get: function() {
        if (this._isFull === undefined) this._isFull = _.sum(this.store) >= this.store.getCapacity();
        return this._isFull;
    },
    enumerable: false, configurable: true
});

// Source memory
Object.defineProperty(Source.prototype, 'memory', {
    configurable: true,
    get: function() {
        if (!Memory.mySourcesMemory) Memory.mySourcesMemory = {};
        return Memory.mySourcesMemory[this.id] = Memory.mySourcesMemory[this.id] || {};
    },
    set: function(val) { Memory.mySourcesMemory[this.id] = val; }
});
```

---

## Private Server on Ubuntu (MongoDB + Redis)

### Prerequisites
- Ubuntu 16.04+
- 2+ cores, 2GB+ RAM (avoid burstable CPUs like AWS t2)
- Install: `build-essential tcl git`

### Install Node.js 8
```bash
curl -sL https://deb.nodesource.com/setup_8.x | sudo -E bash -
sudo apt install -y nodejs
```

### Install MongoDB 3.6
```bash
sudo apt-key adv --keyserver hkp://keyserver.ubuntu.com:80 --recv 2930ADAE8CAF5059EE73BB4B58712A2291FA4AD5
echo "deb http://repo.mongodb.org/apt/ubuntu xenial/mongodb-org/3.6 multiverse" | sudo tee /etc/apt/sources.list.d/mongodb-org-3.6.list
sudo apt update
sudo apt-get install -y mongodb-org
sudo systemctl start mongod
sudo systemctl enable mongod
```

### Install Redis
```bash
sudo apt install software-properties-common
sudo add-apt-repository ppa:chris-lea/redis-server
sudo apt update
sudo apt install redis-server
```

### Setup Screeps User
```bash
sudo adduser --disabled-password --gecos "" screeps
sudo su screeps
mkdir ~/world && cd ~/world
npm install screeps
npx screeps init  # Configure .screepsrc (set runners/processors)
```

### Install Mods
```bash
npm install screepsmod-mongo screepsmod-auth screepsmod-tickrate screepsmod-admin-utils screepsmod-features
```

**mods.json:**
```json
{
  "mods": [
    "node_modules/screepsmod-mongo/index.js",
    "node_modules/screepsmod-auth/index.js",
    "node_modules/screepsmod-tickrate/index.js",
    "node_modules/screepsmod-admin-utils/index.js",
    "node_modules/screepsmod-features/index.js"
  ],
  "bots": { "simplebot": "node_modules/@screeps/simplebot/src" }
}
```

### Initialize Database
```bash
# Terminal 1
cd ~/world && npx screeps start

# Terminal 2
sudo su screeps
cd ~/world && npx screeps cli
> system.resetAllData()

# Stop server in Terminal 1
```

### Systemd Service
```ini
# /etc/systemd/system/screeps-world.service
[Unit]
Description=Screeps Server (world)
Wants=network-online.target
After=network-online.target

[Service]
Type=simple
WorkingDirectory=/home/screeps/world
ExecStart=/home/screeps/world/node_modules/screeps/bin/screeps.js start
User=screeps
Group=screeps

[Install]
WantedBy=multi-user.target
```

```bash
sudo systemctl daemon-reload
sudo systemctl start screeps-world
sudo systemctl enable screeps-world
```

---

## Simultaneous Actions

### Action Priority (Rightmost Wins)
```
Pipeline 1: harvest → build → repair → upgradeController
Pipeline 2: move → moveTo → moveByPath → pull
Pipeline 3: transfer → drop
Pipeline 4: rangedAttack → rangedMassAttack → rangedHeal
Pipeline 5: attack
Pipeline 6: heal
Pipeline 7: claimController → attackController → reserveController → signController
```

### Examples
```javascript
// Same pipeline - only rightmost executes
creep.build(site);    // ERR_NOT_ENOUGH_ENERGY
creep.harvest(src);   // OK - executes, gains energy
// Next tick:
creep.build(site);    // OK - executes
creep.harvest(src);   // OK but BLOCKED by build

// Different pipelines - all execute
creep.moveTo(target);
creep.rangedMassAttack();
creep.heal(target);
creep.transfer(target, RESOURCE_ENERGY, 50);
creep.drop(RESOURCE_ENERGY, 10);
creep.pickup(energy);
creep.claimController(controller);
```

### Energy Conflicts
- Enough energy for all → all execute
- Not enough → only rightmost in pipeline executes

### Same Method Called Multiple Times
```javascript
creep.moveTo(target);  // ignored
creep.move(RIGHT);     // ignored
creep.move(LEFT);      // EXECUTES
```

### Notes
1. Healing full HP / repairing undamaged still returns `OK` and blocks pipeline
2. Can't `transfer` multiple times per tick
3. `CARRY` methods use energy available at **tick start** (game loop semantics)

---

## CPU Limit Details

### How It Works
- **Simulation**: Browser-based, unlimited CPU
- **Online**: Server-based, CPU time limited per tick

### Limits
- **Base**: 20 CPU (no subscription)
- **With CPU Unlock**: 10 CPU per GCL (max 300)
- **Bucket**: Accumulates unused CPU (max 10,000)
- **Burst**: Up to 500 CPU/tick from bucket

```javascript
Game.cpu.limit       // Account limit (20 or GCL*10)
Game.cpu.tickLimit   // Actual limit this tick (limit + bucket, max 500)
Game.cpu.bucket      // Accumulated CPU
```

### Example
- Limit: 150 CPU
- Usage: 100 CPU/tick
- Bucket gains: 50/tick
- After 200 ticks: 10,000 bucket (full)
- Can burst: 500 CPU for 20 ticks, or 250 CPU for 40 ticks

### Planning
```javascript
if (Game.cpu.bucket > 5000) {
    // Expensive pathfinding
    PathFinder.search(...);
}

// Check mid-tick
if (Game.cpu.getUsed() > Game.cpu.tickLimit * 0.8) {
    // Skip non-critical tasks
}
```

---

## Changelog

This page tracks game updates. See official blog for history:
- `http://blog.screeps.com/categories/Changelogs/`

---

## Contributed Articles

### Advanced Grunt Usage (tedivm)
Complete Grunt setup with credentials security, folder flattening, versioning, private server deploy, code formatting, and stats.

### Caching Overview (tedivm)
Memory vs Global vs Require cache, serialization costs, CostMatrix compression, TTL strategies.

### Modifying Prototypes (Helam)
Prototype method addition/override, argument handling, practical examples (auto-spawn, observer protection), custom properties with `Object.defineProperty`.

### Private Server Ubuntu (tedivm)
Step-by-step MongoDB + Redis private server setup with systemd service.