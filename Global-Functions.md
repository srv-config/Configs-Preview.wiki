# Global Functions Reference

Complete reference for all server functions exposed to Lua scripting system.

**Function Call Methods:**
- **Namespace:** `Player.GetObjByIndex(index)` ✅ PREFERRED (organized, clear)
Both methods have **identical performance** (zero overhead). Namespaces are implemented via dual-binding in C++.

---

## Table of Contents

- [Server](#server-namespace)
- [Object](#object-namespace)
- [Player](#player-namespace)
- [Coin](#coin-namespace)
- [Combat](#combat-namespace)
- [Stats](#stats-namespace)
- [Inventory](#inventory-namespace)
- [Item](#item-namespace)
- [Monster](#monster-namespace)
- [Event](#event-namespace)
- [NPC](#npc-namespace)
- [ItemBag](#itembag-namespace)
- [Buff](#buff-namespace)
- [Skill](#skill-namespace)
- [Viewport](#viewport-namespace)
- [Move](#move-namespace)
- [Party](#party-namespace)
- [DB](#db-namespace)
- [Message](#message-namespace)
- [Timer](#timer-namespace)
- [ActionTick](#actiontick-namespace)
- [Scheduler](#scheduler-namespace)
- [Utility](#utility-namespace)
- [Log](#log-namespace)
- [Lang](#lang-namespace)
- [UI](#ui-namespace)
- [Net](#net-namespace)
- [Script Loading](#script-loading)

---

## Server Namespace

Server configuration and information functions.

### Server.GetCode

```lua
Server.GetCode()
```


**Returns:** `int` - Unique server code identifier

**Description:** Returns the unique server code identifier of current game server.

**Usage:**
```lua
local serverCode = Server.GetCode()
Log.Add(string.format("Server Code: %d", serverCode))
```

---

### Server.GetName

```lua
Server.GetName()
```


**Returns:** `string` - Server display name

**Description:** Returns the display name of current game server.

**Usage:**
```lua
local serverName = Server.GetName()
Log.Add("Server: " .. serverName)
Message.Send(0, -1, 1, string.format("Welcome to %s!", serverName))
```

---

### Server.GetVIPLevel

```lua
Server.GetVIPLevel()
```


**Returns:** `int` - VIP level setting (`-1` if not set)

**Description:** Returns VIP level setting of current game server.

**Usage:**
```lua
local vipLevel = Server.GetVIPLevel()
if vipLevel > 0 then
    Log.Add(string.format("VIP Level: %d", vipLevel))
end
```

---

### Server.IsNonPvP

```lua
Server.IsNonPvP()
```


**Returns:** `bool` - `true` if PvP disabled, `false` otherwise

**Description:** Returns whether server has PvP disabled globally.

**Usage:**
```lua
if Server.IsNonPvP() then
    Log.Add("PvP is disabled on this server")
    Message.Send(0, iPlayerIndex, 0, "This is a non-PvP server")
end
```

---

### Server.Is28Option

```lua
Server.Is28Option()
```


**Returns:** `bool` - `true` if +28 enabled, `false` otherwise

**Description:** Returns whether server has item option +28 enabled globally.

**Usage:**
```lua
if Server.Is28Option() then
    -- Allow creation of +28 items
    itemInfo.Option3 = 7  -- +28
end
```

---

### Server.GetClassPointsPerLevel

```lua
Server.GetClassPointsPerLevel(iPlayerClassType)
```


**Parameters:**
- `iPlayerClassType` (int): Character class type

**Returns:** `int` - Stat points gained per level for specified class

**Description:** Returns stat points gained per level for specified character class. This is a game rule setting.

**Usage:**
```lua
local pointsPerLevel = Server.GetClassPointsPerLevel(Enums.CharacterClassType.WIZARD)
Log.Add(string.format("Wizard gets %d points per level", pointsPerLevel))
```

---

## Object Namespace

Object management and limits.

### Object.GetMax

```lua
Object.GetMax()
```


**Returns:** `int` - Maximum total object count

**Description:** Returns maximum total object count (monsters + players + summons).

**Usage:**
```lua
local maxObjects = Object.GetMax()
Log.Add(string.format("Max objects: %d", maxObjects))
```

---

### Object.GetMaxMonster

```lua
Object.GetMaxMonster()
```


**Returns:** `int` - Maximum monster count

**Description:** Returns maximum monster object count.

**Usage:**
```lua
local maxMonsters = Object.GetMaxMonster()
```

---

### Object.GetMaxUser

```lua
Object.GetMaxUser()
```


**Returns:** `int` - Maximum user count

**Description:** Returns maximum player object count (online + queue).

**Usage:**
```lua
local maxUsers = Object.GetMaxUser()
```

---

### Object.GetMaxOnlineUser

```lua
Object.GetMaxOnlineUser()
```

> ⚠️ **Not available in s6** - This function does not exist in the s6 build.

**Returns:** `int` - Maximum online player capacity

**Description:** Returns maximum online player capacity.

**Usage:**
```lua
local maxOnline = Object.GetMaxOnlineUser()
Log.Add(string.format("Max online players: %d", maxOnline))
```

---

### Object.GetMaxQueueUser

```lua
Object.GetMaxQueueUser()
```

> ⚠️ **Not available in s6** - This function does not exist in the s6 build.

**Returns:** `int` - Maximum queue player capacity

**Description:** Returns maximum queue player capacity.

**Usage:**
```lua
local maxQueue = Object.GetMaxQueueUser()
```

---

### Object.GetMaxItem

```lua
Object.GetMaxItem()
```


**Returns:** `int` - Maximum item on ground count

**Description:** Returns maximum item on ground count.

**Usage:**
```lua
local maxItems = Object.GetMaxItem()
```

---

### Object.GetMaxSummonMonster

```lua
Object.GetMaxSummonMonster()
```


**Returns:** `int` - Maximum summoned monster count

**Description:** Returns maximum summoned monster count.

**Usage:**
```lua
local maxSummons = Object.GetMaxSummonMonster()
```

---

### Object.GetStartUserIndex

```lua
Object.GetStartUserIndex()
```


**Returns:** `int` - Starting index of player object range

**Description:** Returns starting index of player object range. Use for iterating through players.

**Usage:**
```lua
local startIndex = Object.GetStartUserIndex()
local Player.IsConnected = Player.IsConnected

for i = startIndex, Object.GetMaxUser() - 1 do
    if Player.IsConnected(i) then
        local oPlayer = Player.GetObjByIndex(i)
        -- Process player
    end
end
```

---

### Object.ForEach

```lua
Object.ForEach(callback)
```

**Parameters:**
- `callback` (function): Callback function called for each object. Receives `oObject` (object). Return `false` to break iteration.

**Returns:** None

**Description:** Iterates through ALL objects including players, monsters, summons, and items. Skips empty slots (OBJ_EMPTY). Use when you need to process all object types.

**Usage:**
```lua
-- Count players and monsters separately using dedicated iterators
local playerCount = 0
local monsterCount = 0

Object.ForEachPlayer(function(oPlayer)
    playerCount = playerCount + 1
    return true
end)

Object.ForEachMonster(function(oMonster)
    monsterCount = monsterCount + 1
    return true
end)

Log.Add(string.format("Objects: %d players, %d monsters", playerCount, monsterCount))

-- Find players at specific coordinates
local targetX, targetY = 100, 100
Object.ForEachPlayer(function(oPlayer)
    if oPlayer.X == targetX and oPlayer.Y == targetY then
        Log.Add(string.format("Found player %s at (%d, %d)", 
            oPlayer.AccountId, targetX, targetY))
        return false  -- break
    end
    return true
end)
```

---

### Object.ForEachPlayer

```lua
Object.ForEachPlayer(callback)
```

**Parameters:**
- `callback` (function): Callback function called for each player. Receives `oPlayer` (object). Return `false` to break iteration.

**Returns:** None

**Description:** Iterates through all connected players (PLAYER_PLAYING state). High-performance C++ iteration - 10-20x faster than Lua loops.

**Usage:**
```lua
-- Count online players
local playerCount = 0
Object.ForEachPlayer(function(oPlayer)
    playerCount = playerCount + 1
    return true  -- continue
end)
Log.Add(string.format("Players online: %d", playerCount))

-- Find specific player (break early)
Object.ForEachPlayer(function(oPlayer)
    if oPlayer.Name == "TargetPlayer" then
        Log.Add("Found player!")
        return false  -- break
    end
    return true  -- continue
end)

-- Send message to all high-level players
Object.ForEachPlayer(function(oPlayer)
    if oPlayer.Level >= 400 then
        Message.Send(0, oPlayer.Index, 1, "Elite player bonus!")
    end
    return true
end)
```

---

### Object.ForEachPlayerOnMap

```lua
Object.ForEachPlayerOnMap(mapNumber, callback)
```

**Parameters:**
- `mapNumber` (int): Map number to filter by
- `callback` (function): Callback function called for each player on map. Receives `oPlayer` (object). Return `false` to break iteration.

**Returns:** None

**Description:** Iterates through players on specific map only. More efficient than filtering manually.

**Usage:**
```lua
-- Count players in Lorencia
local lorenciaPlayers = 0
Object.ForEachPlayerOnMap(0, function(oPlayer)
    lorenciaPlayers = lorenciaPlayers + 1
    return true
end)
Log.Add(string.format("Lorencia players: %d", lorenciaPlayers))

-- Award bonus to all players in Devias
Object.ForEachPlayerOnMap(2, function(oPlayer)
    Player.SetMoney(oPlayer.Index, 1000000, false)
    Message.Send(0, oPlayer.Index, 0, "Devias bonus: 1kk zen!")
    return true
end)

-- Teleport all players from specific map
Object.ForEachPlayerOnMap(10, function(oPlayer)
    Move.ToMap(oPlayer.Index, 0, 130, 130)  -- To Lorencia
    return true
end)
```

---

### Object.ForEachMonster

```lua
Object.ForEachMonster(callback)
```

**Parameters:**
- `callback` (function): Callback function called for each monster. Receives `oMonster` (object). Return `false` to break iteration.

**Returns:** None

**Description:** Iterates through all alive monsters on server.

**Usage:**
```lua
-- Count all monsters
local monsterCount = 0
Object.ForEachMonster(function(oMonster)
    monsterCount = monsterCount + 1
    return true
end)
Log.Add(string.format("Total monsters: %d", monsterCount))

-- Heal all monsters
Object.ForEachMonster(function(oMonster)
    oMonster.Life = oMonster.MaxLife
    return true
end)

-- Find specific monster class
Object.ForEachMonster(function(oMonster)
    if oMonster.Class == 275 then  -- Golden Goblin
        Log.Add(string.format("Golden Goblin at map %d", oMonster.MapNumber))
    end
    return true
end)
```

---

### Object.ForEachMonsterOnMap

```lua
Object.ForEachMonsterOnMap(mapNumber, callback)
```

**Parameters:**
- `mapNumber` (int): Map number to filter by
- `callback` (function): Callback function called for each monster on map. Receives `oMonster` (object). Return `false` to break iteration.

**Returns:** None

**Description:** Iterates through monsters on specific map only.

**Usage:**
```lua
-- Kill all monsters in Devias
Object.ForEachMonsterOnMap(2, function(oMonster)
    oMonster.Life = 0
    oMonster.Live = false
    return true
end)

-- Buff monsters in specific map
Object.ForEachMonsterOnMap(10, function(oMonster)
    oMonster.AddLife = oMonster.AddLife + 5000
    oMonster.Life = math.min(oMonster.Life + 5000, oMonster.MaxLife)
    return true
end)

-- Count monsters by map
local counts = {}
for mapNum = 0, 10 do
    local count = 0
    Object.ForEachMonsterOnMap(mapNum, function(oMonster)
        count = count + 1
        return true
    end)
    if count > 0 then
        Log.Add(string.format("Map %d: %d monsters", mapNum, count))
    end
end
```

---

### Object.ForEachMonsterByClass

```lua
Object.ForEachMonsterByClass(monsterClass, callback)
```

**Parameters:**
- `monsterClass` (int): Monster class ID to filter by
- `callback` (function): Callback function called for each monster of specified class. Receives `oMonster` (object). Return `false` to break iteration.

**Returns:** None

**Description:** Iterates through monsters of specific class type only.

**Usage:**
```lua
-- Find all Golden Goblins
Object.ForEachMonsterByClass(275, function(oMonster)
    Log.Add(string.format("Golden Goblin: Map %d at (%d, %d)", 
        oMonster.MapNumber, oMonster.X, oMonster.Y))
    return true
end)

-- Kill all White Wizards
Object.ForEachMonsterByClass(230, function(oMonster)
    oMonster.Life = 0
    oMonster.Live = false
    return true
end)

-- Count specific monster type
local bossCount = 0
Object.ForEachMonsterByClass(666, function(oMonster)  -- Boss class
    bossCount = bossCount + 1
    return true
end)
Log.Add(string.format("Boss count: %d", bossCount))
```

---

### Object.ForEachPartyMember

```lua
Object.ForEachPartyMember(partyNumber, callback)
```

**Parameters:**
- `partyNumber` (int): Party number (from `oPlayer.PartyNumber`)
- `callback` (function): Callback function called for each party member. Receives `oPlayer` (object). Return `false` to break iteration.

**Returns:** None

**Description:** Iterates through all members of specified party.

**Usage:**
```lua
-- Award bonus to entire party
function AwardPartyBonus(iPlayerIndex)
    local oPlayer = Player.GetObjByIndex(iPlayerIndex)
    
    if oPlayer ~= nil and oPlayer.PartyNumber >= 0 then
        Object.ForEachPartyMember(oPlayer.PartyNumber, function(oMember)
            Player.SetMoney(oMember.Index, 5000000, false)
            Message.Send(0, oMember.Index, 1, "Party bonus: 5kk zen!")
            return true
        end)
    end
end

-- Check if party is in same location
function IsPartyInMap(partyNumber, targetMap)
    local allInMap = true
    
    Object.ForEachPartyMember(partyNumber, function(oMember)
        if oMember.MapNumber ~= targetMap then
            allInMap = false
            return false  -- break early
        end
        return true
    end)
    
    return allInMap
end

-- Send party-wide message
function PartyBroadcast(partyNumber, message)
    Object.ForEachPartyMember(partyNumber, function(oMember)
        Message.Send(0, oMember.Index, 0, message)
        return true
    end)
end
```

---

### Object.ForEachGuildMember

```lua
Object.ForEachGuildMember(guildName, callback)
```

**Parameters:**
- `guildName` (string): Guild name to filter by
- `callback` (function): Callback function called for each guild member. Receives `oPlayer` (object). Return `false` to break iteration.

**Returns:** None

**Description:** Iterates through all online members of specified guild.

**Usage:**
```lua
-- Send guild-wide message
function GuildBroadcast(guildName, message)
    Object.ForEachGuildMember(guildName, function(oMember)
        Message.Send(0, oMember.Index, 2, message)
        return true
    end)
end

-- Count online guild members
function GetOnlineGuildCount(guildName)
    local count = 0
    
    Object.ForEachGuildMember(guildName, function(oMember)
        count = count + 1
        return true
    end)
    
    return count
end

-- Award guild achievement reward
Object.ForEachGuildMember("TopGuild", function(oMember)
    Player.SetMoney(oMember.Index, 10000000, false)
    Message.Send(0, oMember.Index, 1, "Guild achievement reward!")
    return true
end)

-- Check if all guild members are in same map
function IsGuildInSameMap(guildName, targetMap)
    local allInMap = true
    
    Object.ForEachGuildMember(guildName, function(oMember)
        if oMember.MapNumber ~= targetMap then
            allInMap = false
            return false  -- break early
        end
        return true
    end)
    
    return allInMap
end
```

---

### Object.ForEachNearby

```lua
Object.ForEachNearby(centerIndex, range, callback)
```

**Parameters:**
- `centerIndex` (int): Center object index
- `range` (int): Range in map units
- `callback` (function): Callback function called for each nearby object. Receives `oObject` (object) and `distance` (int). Return `false` to break iteration.

**Returns:** None

**Description:** Iterates through all objects within specified range of center object. Automatically calculates distance and filters by same map.

**Usage:**
```lua
-- AOE buff to nearby players
function ApplyAOEBuff(iPlayerIndex, range)
    local oCenter = Player.GetObjByIndex(iPlayerIndex)
    if not oCenter then return end
    
    Object.ForEachPlayerOnMap(oCenter.MapNumber, function(oPlayer)
        local dx = math.abs(oPlayer.X - oCenter.X)
        local dy = math.abs(oPlayer.Y - oCenter.Y)
        local distance = math.sqrt(dx * dx + dy * dy)
        
        if distance <= range then
            Buff.Add(oPlayer.Index, 50, 0, 100, 0, 0, 60, 0, iPlayerIndex)
            Message.Send(0, oPlayer.Index, 0, "AOE buff applied!")
        end
        return true
    end)
end

-- Find nearest monster to player
function FindNearestMonster(iPlayerIndex)
    local nearestMonster = nil
    local nearestDistance = 999999
    local oCenter = Player.GetObjByIndex(iPlayerIndex)
    if not oCenter then return nil, 0 end
    
    Object.ForEachMonsterOnMap(oCenter.MapNumber, function(oMonster)
        local dx = math.abs(oMonster.X - oCenter.X)
        local dy = math.abs(oMonster.Y - oCenter.Y)
        local distance = math.sqrt(dx * dx + dy * dy)
        
        if distance < nearestDistance and distance <= 50 then
            nearestMonster = oMonster
            nearestDistance = distance
        end
        return true
    end)
    
    return nearestMonster, nearestDistance
end

-- Count players in area
function CountPlayersInArea(iCenterIndex, radius)
    local count = 0
    local oCenter = Player.GetObjByIndex(iCenterIndex)
    if not oCenter then return 0 end
    
    Object.ForEachPlayerOnMap(oCenter.MapNumber, function(oPlayer)
        local dx = math.abs(oPlayer.X - oCenter.X)
        local dy = math.abs(oPlayer.Y - oCenter.Y)
        local distance = math.sqrt(dx * dx + dy * dy)
        
        if distance <= radius then
            count = count + 1
        end
        return true
    end)
    
    return count
end
```

---

### Object.CountPlayersOnMap

```lua
Object.CountPlayersOnMap(mapNumber)
Object.CountPlayersOnMap(mapNumber, filter)
```

**Parameters:**
- `mapNumber` (int): Map number
- `filter` (function, optional): Filter callback. Receives `oPlayer`, returns `true` to count, `false` to skip

**Returns:** `int` - Number of players matching criteria

**Description:** Count players on specific map. Optional filter callback allows custom conditions for flexible counting without full iteration overhead.

**Usage:**
```lua
-- Simple count (all players)
local totalPlayers = Object.CountPlayersOnMap(0)
if totalPlayers > 50 then
    Log.Add("Lorencia is crowded!")
end

-- Count high level players
local elitePlayers = Object.CountPlayersOnMap(0, function(oPlayer)
    return oPlayer.Level >= 400
end)

-- Count VIP players (0 = basic VIP, -1 = no VIP)
local vipCount = Object.CountPlayersOnMap(0, function(oPlayer)
    return oPlayer.userData.VipType >= 0
end)

-- Count players with specific stats
local strongPlayers = Object.CountPlayersOnMap(0, function(oPlayer)
    return oPlayer.userData.Strength >= 1000 and oPlayer.userData.Agility >= 1000
end)

-- Complex event validation
local readyPlayers = Object.CountPlayersOnMap(10, function(oPlayer)
    return oPlayer.Level >= 400 
       and oPlayer.PartyNumber >= 0
       and oPlayer.userData.Resets >= 5
       and oPlayer.userData.Money >= 10000000
end)

-- Count players in area
local playersInArea = Object.CountPlayersOnMap(2, function(oPlayer)
    return oPlayer.X >= 100 and oPlayer.X <= 150 
       and oPlayer.Y >= 100 and oPlayer.Y <= 150
end)

-- Check all maps for high level players
for mapNum = 0, 10 do
    local count = Object.CountPlayersOnMap(mapNum, function(oPlayer)
        return oPlayer.Level >= 400
    end)
    if count > 0 then
        Log.Add(string.format("Map %d: %d elite players", mapNum, count))
    end
end
```

---

### Object.CountMonstersOnMap

```lua
Object.CountMonstersOnMap(mapNumber)
Object.CountMonstersOnMap(mapNumber, filter)
```

**Parameters:**
- `mapNumber` (int): Map number
- `filter` (function, optional): Filter callback. Receives `oMonster`, returns `true` to count, `false` to skip

**Returns:** `int` - Number of monsters matching criteria

**Description:** Count monsters on specific map. Optional filter callback allows custom conditions for flexible counting.

**Usage:**
```lua
-- Simple count (all monsters)
local totalMonsters = Object.CountMonstersOnMap(2)
if totalMonsters < 10 then
    Log.Add("Devias needs respawn!")
end

-- Count boss monsters
local bossCount = Object.CountMonstersOnMap(2, function(oMonster)
    return oMonster.Class >= 200 and oMonster.Class <= 250
end)

-- Count specific monster type
local goldenGoblins = Object.CountMonstersOnMap(0, function(oMonster)
    return oMonster.Class == 275
end)

-- Count high HP monsters
local tankMonsters = Object.CountMonstersOnMap(2, function(oMonster)
    return oMonster.Life > 50000
end)

-- Count monsters in area
local monstersInArea = Object.CountMonstersOnMap(3, function(oMonster)
    return oMonster.X >= 50 and oMonster.X <= 100 
       and oMonster.Y >= 50 and oMonster.Y <= 100
end)

-- Count low HP monsters (for AOE finish)
local lowHpMonsters = Object.CountMonstersOnMap(2, function(oMonster)
    local hpPercent = (oMonster.Life / oMonster.MaxLife) * 100
    return hpPercent < 20
end)

-- Event validation
function CanStartBossEvent(mapNumber)
    -- Check if any monsters remain
    local monsterCount = Object.CountMonstersOnMap(mapNumber)
    if monsterCount > 0 then
        return false, "Map has monsters"
    end
    
    -- Check if enough players ready
    local readyPlayers = Object.CountPlayersOnMap(mapNumber, function(oPlayer)
        return oPlayer.Level >= 400 and oPlayer.PartyNumber >= 0
    end)
    
    if readyPlayers < 5 then
        return false, "Not enough players"
    end
    
    return true, "Event can start"
end
```

---

### Object.AddMonster

```lua
Object.AddMonster(iMonIndex, iMapNumber, iBeginX, iBeginY, iEndX, iEndY, iMonAttr)
```

**Parameters:**
- `iMonIndex` (int): Monster class ID (same as `oMonster.Class`)
- `iMapNumber` (int): Map to spawn the monster on
- `iBeginX` (int): Spawn area start X coordinate
- `iBeginY` (int): Spawn area start Y coordinate
- `iEndX` (int): Spawn area end X coordinate
- `iEndY` (int): Spawn area end Y coordinate
- `iMonAttr` (int): Elemental attribute - use `Enums.ElementType` values, `0` for none

**Returns:** `int` - Object index of the spawned monster, or `-1` on failure

**Description:** Spawns a monster of the given class on the specified map. The actual position is
chosen randomly within the defined bounding box. The monster is fully initialized and enters the
world immediately. If `iMonAttr > 0` the monster's pentagram main attribute is overridden.

**Notes:**
- Returns `-1` if the server object pool is full or `gObjSetMonster` fails.
- `iBeginX`/`iBeginY` can equal `iEndX`/`iEndY` to spawn at a fixed point.

**Usage:**
```lua
-- Spawn a Balrog at a fixed position on Devias (map 2)
local monIndex = Object.AddMonster(26, 2, 100, 100, 100, 100, 0)
if monIndex >= 0 then
    Log.Add(string.format("Spawned Balrog at index %d", monIndex))
end

-- Spawn a Fire-element boss in a random area
local monIndex = Object.AddMonster(275, 7, 50, 50, 80, 80, Enums.ElementType.FIRE)
if monIndex < 0 then
    Log.Add("[Error] Failed to spawn boss - object pool may be full")
end

-- Spawn wave of monsters for event
function SpawnEventWave(mapNumber, monClass, count, x1, y1, x2, y2)
    local spawned = 0
    for i = 1, count do
        local idx = Object.AddMonster(monClass, mapNumber, x1, y1, x2, y2, 0)
        if idx >= 0 then
            spawned = spawned + 1
        end
    end
    Log.Add(string.format("Spawned %d/%d monsters on map %d", spawned, count, mapNumber))
    return spawned
end
```

---

### Object.AddNPC

```lua
Object.AddNPC(iNPCIndex, iMapNumber, iX, iY, iNpcType)
```

**Parameters:**
- `iNPCIndex` (int): NPC class ID
- `iMapNumber` (int): Map number
- `iX` (int): X coordinate
- `iY` (int): Y coordinate
- `iNpcType` (int): NPC type - use `Enums.NPCType` values

**Returns:** `int` - Object index of the spawned NPC, or `-1` on failure

**Description:** Spawns an NPC at a fixed tile on the given map. Unlike `Object.AddMonster`,
which takes a bounding box, an NPC stands on a single coordinate.

**Usage:**
```lua
-- Place an NPC at a fixed tile (see Enums.NPCType for the type value)
local idx = Object.AddNPC(253, 0, 127, 90, 0)
if idx < 0 then
    Log.Add("[Error] Failed to spawn NPC")
end
```

---

### Object.DelMonster

```lua
Object.DelMonster(aIndex)
```

**Parameters:**
- `aIndex` (int): Object index of the monster to remove

**Returns:** `int` - Result of internal `gObjDel` call

**Description:** Immediately removes the monster at the given object index from the world.
Use the index returned by `Object.AddMonster` or obtained from an iterator callback.

**Usage:**
```lua
-- Remove a specific monster by index
Object.DelMonster(monIndex)

-- Clear all monsters of a class from a map
Object.ForEachMonsterOnMap(mapNumber, function(oMonster)
    if oMonster.Class == 275 then
        Object.DelMonster(oMonster.Index)
    end
    return true
end)

-- Spawn and schedule removal after 60 seconds
local idx = Object.AddMonster(26, 2, 100, 100, 100, 100, 0)
if idx >= 0 then
    Timer.Create(60000, "remove_monster_" .. idx, function()
        Object.DelMonster(idx)
    end)
end
```

---

## Player Namespace

Player management and operations.

### Player.IsConnected

```lua
Player.IsConnected(iPlayerIndex)
```


**Parameters:**
- `iPlayerIndex` (int): Player object index

**Returns:** `bool` - `true` if connected and playing, `false` otherwise

**Description:** Checks if player at given index is connected and in PLAYER_PLAYING state.

**Usage:**
```lua
if Player.IsConnected(iPlayerIndex) then
    Log.Add("Player is online and playing")
end
```

---

### Player.GetObjByIndex

```lua
Player.GetObjByIndex(iPlayerIndex)
```


**Parameters:**
- `iPlayerIndex` (int): Player object index

**Returns:** `object` - Player object (stObject), or `nil` if not found

**Description:** Returns player object at specified index.

**Usage:**
```lua
local oPlayer = Player.GetObjByIndex(iPlayerIndex)
if oPlayer ~= nil then
    Log.Add(string.format("Player: %s, Level: %d", oPlayer.Name, oPlayer.Level))
end
```

---

### Player.GetObjByName

```lua
Player.GetObjByName(szPlayerName)
```


**Parameters:**
- `szPlayerName` (string): Player character name

**Returns:** `object` - Player object (stObject), or `nil` if not found

**Description:** Looks up an online player by character name and returns their object,
scanning the player list with an early exit on the first match. Returns `nil` when no
online player has that name (offline, or the name is wrong). This is the by-name lookup
for the whole server - it is bound only under `Player`.

**Usage:**
```lua
-- Find a player and teleport them
local oTarget = Player.GetObjByName("PlayerName")
if oTarget ~= nil then
    Move.ToMap(oTarget.Index, 0, 130, 130)
    Log.Add(string.format("Teleported %s", oTarget.Name))
else
    Log.Add("Player not found or offline")
end

-- Check if a player is online
function IsPlayerOnline(playerName)
    return Player.GetObjByName(playerName) ~= nil
end
```

---

### Player.GetIndexByName

```lua
Player.GetIndexByName(szPlayerName)
```


**Parameters:**
- `szPlayerName` (string): Player character name

**Returns:** `int` - Player index, or `-1` if not found

**Description:** Finds player by name and returns their index.

**Usage:**
```lua
local index = Player.GetIndexByName("PlayerName")
if index >= 0 then
    Log.Add(string.format("Player found at index: %d", index))
    Message.Send(0, index, 0, "Hello!")
end
```

---

### Player.SetMoney

```lua
Player.SetMoney(iPlayerIndex, iAmount, bResetMoney)
```


**Parameters:**
- `iPlayerIndex` (int): Player object index
- `iAmount` (int): Zen amount (can be negative to subtract)
- `bResetMoney` (bool): If `true`, resets to 0 first

**Returns:** None

**Description:** Sets or modifies player's zen currency.

**Usage:**
```lua
-- Add 1,000,000 zen
Player.SetMoney(iPlayerIndex, 1000000, false)

-- Reset and set to 5,000,000 zen
Player.SetMoney(iPlayerIndex, 5000000, true)

-- Subtract 500,000 zen
Player.SetMoney(iPlayerIndex, -500000, false)
```

---



### Player.SaveCharacter
Save character data to database.

```lua
Player.SaveCharacter(oPlayer)
```

**Parameters:**
- `oPlayer` (object): Player object (stObject)

**Example:**
```lua
local oPlayer = Player.GetObjByIndex(100)
Player.SetMoney(oPlayer.Index, 100000, false)
Player.SaveCharacter(oPlayer)
Log.Add(string.format("Saved character: %s", oPlayer.Name))
```


### Player.SetExp
Send experience packet to player (required after modifying oPlayer.Experience).

```lua
Player.SetExp(playerIndex, targetIndex, exp, attackDamage, msbFlag, monsterType)
```

**Parameters:**
- `playerIndex` (number): Player index receiving experience
- `targetIndex` (number): Source index (monster/player that gave exp)
- `exp` (number): Experience amount
- `attackDamage` (number): Damage dealt (for display)
- `msbFlag` (boolean): Master Skill Book flag
- `monsterType` (number): Monster type ID

**Example:**
```lua
-- Give experience from custom event
local oPlayer = Player.GetObjByIndex(100)
oPlayer.Experience = oPlayer.Experience + 50000
Player.SetExp(oPlayer.Index, -1, 50000, 0, false, 0)

-- Give experience after killing custom boss
function OnBossKilled(oPlayer, bossIndex)
    local expReward = 100000
    oPlayer.Experience = oPlayer.Experience + expReward
    Player.SetExp(oPlayer.Index, bossIndex, expReward, 0, false, 0)
    Message.Send(oPlayer.Index, 0, string.format("Gained %d experience!", expReward))
end

-- Party experience distribution
function GivePartyExp(partyLeaderIndex, totalExp)
    local partyCount = Party.GetCount(partyLeaderIndex)
    local expPerMember = math.floor(totalExp / partyCount)
    
    Object.ForEachPartyMember(partyLeaderIndex, function(oPlayer)
        oPlayer.Experience = oPlayer.Experience + expPerMember
        Player.SetExp(oPlayer.Index, -1, expPerMember, 0, false, 0)
    end)
end
```

**Notes:**
- Always call after modifying `oPlayer.Experience`
- Use `targetIndex = -1` for non-combat experience
- `msbFlag` and `monsterType` can be `false` and `0` for custom exp


### Player.SetRuud

```lua
Player.SetRuud(iPlayerIndex, iRuud, iObtainedRuud, bIsObtainedRuud)
```

> ⚠️ **Not available in s6** - This function does not exist in the s6 build.

**Parameters:**
- `iPlayerIndex` (int): Player object index
- `iRuud` (int): Base Ruud value (used when `iObtainedRuud = 0`)
- `iObtainedRuud` (int): Ruud to add (>0) or subtract (<0)
- `bIsObtainedRuud` (bool): Show notification if `true`

**Returns:** None

**Description:** Sets or modifies player's Ruud currency.

**Usage:**
```lua
-- Add 1000 Ruud with notification
Player.SetRuud(iPlayerIndex, 0, 1000, true)

-- Set to exactly 5000 Ruud
Player.SetRuud(iPlayerIndex, 5000, 0, false)

-- Subtract 500 Ruud
Player.SetRuud(iPlayerIndex, 0, -500, false)
```

---

### Player.DoReset

```lua
Player.DoReset(iPlayerIndex)
```

> ⚠️ **Not available in s6** - This function does not exist in the s6 build.

**Parameters:**
- `iPlayerIndex` (int): Player object index

**Returns:** None

**Description:** Performs character reset operation for specified player.

**Usage:**
```lua
Player.DoReset(iPlayerIndex)
Log.Add(string.format("Player %d performed reset", iPlayerIndex))
```

---

### Player.GetEvo

```lua
Player.GetEvo(iPlayerIndex)
```


**Parameters:**
- `iPlayerIndex` (int): Player object index

**Returns:** `int` - Evolution level (1-5), or `-1` if invalid

**Description:** Returns character evolution/class level.

**Usage:**
```lua
local evo = Player.GetEvo(iPlayerIndex)
if evo >= 3 then
    Log.Add("Player is 3rd class or higher")
    -- Allow 3rd class items
end
```

---

### Player.ReCalc

```lua
Player.ReCalc(iPlayerIndex)
```


**Parameters:**
- `iPlayerIndex` (int): Player object index

**Returns:** None

**Description:** Recalculates all character stats, damage, defense, etc.

**Usage:**
```lua
-- After equipment change
Player.ReCalc(iPlayerIndex)

-- After stat modification
Stats.Set(iPlayerIndex, Enums.StatType.STRENGTH, 100, 0, 0)
Player.ReCalc(iPlayerIndex)
```

---

### Player.SendLife

```lua
Player.SendLife(iPlayerIndex, iLife, flag, iShield)
```

**Parameters:**
- `iPlayerIndex` (int): Player object index
- `iLife` (int): Life value to send
- `flag` (int): Update flag - use `Enums.HPManaUpdateFlag` values
- `iShield` (int): Shield value to send

**Returns:** None

**Description:** Sends a life/shield update packet to the player's client. Must be called
after directly modifying `oPlayer.Life`, `oPlayer.MaxLife`, `oPlayer.Shield`, or
`oPlayer.MaxShield` so the client reflects the change.

**Notes:**
- Use `Enums.HPManaUpdateFlag.CURRENT_HP_MANA` (`255`) to send the current life/shield values.
- Use `Enums.HPManaUpdateFlag.MAX_HP_MANA` (`254`) after a max HP change (level up, stat change, buff).
- Use `Enums.HPManaUpdateFlag.INVENTORY_STATE_RESET` (`253`) to restore inventory interaction after a failed item operation.

**Usage:**
```lua
-- Restore player to full HP and sync client
oPlayer.Life = oPlayer.MaxLife
oPlayer.Shield = oPlayer.MaxShield
Player.SendLife(oPlayer.Index, oPlayer.Life, Enums.HPManaUpdateFlag.CURRENT_HP_MANA, oPlayer.Shield)

-- After a stat change that increases MaxLife, send new max values
Stats.Set(oPlayer.Index, Enums.StatType.VITALITY, oPlayer.userData.Vitality + 10, 0, 0)
Player.ReCalc(oPlayer.Index)
Player.SendLife(oPlayer.Index, (oPlayer.MaxLife + oPlayer.AddLife), Enums.HPManaUpdateFlag.MAX_HP_MANA, (oPlayer.MaxShield + oPlayer.AddShield))
```

---

### Player.SendMana

```lua
Player.SendMana(iPlayerIndex, iMana, flag, iBP)
```

**Parameters:**
- `iPlayerIndex` (int): Player object index
- `iMana` (int): Mana value to send
- `flag` (int): Update flag - use `Enums.HPManaUpdateFlag` values
- `iBP` (int): AG/stamina value to send

**Returns:** None

**Description:** Sends a mana/AG update packet to the player's client. Must be called
after directly modifying `oPlayer.Mana`, `oPlayer.MaxMana`, `oPlayer.BP`, or
`oPlayer.MaxBP` so the client reflects the change.

**Usage:**
```lua
-- Restore mana and AG, then sync client
oPlayer.Mana = oPlayer.MaxMana
oPlayer.BP = oPlayer.MaxBP
Player.SendMana(oPlayer.Index, oPlayer.Mana, Enums.HPManaUpdateFlag.CURRENT_HP_MANA, oPlayer.BP)

-- After a stat change that affects MaxMana
Player.ReCalc(oPlayer.Index)
Player.SendMana(oPlayer.Index, (oPlayer.MaxMana + oPlayer.AddMana), Enums.HPManaUpdateFlag.MAX_HP_MANA, oPlayer.MaxBP)
```

---

### Player.SendExpToolTip

```lua
Player.SendExpToolTip(iPlayerIndex)
```

> ⚠️ **Not available in s6** - This function does not exist in the s6 build.

**Parameters:**
- `iPlayerIndex` (int): Player object index

**Returns:** None

**Description:** Sends the exp tooltip data (static, dynamic, event, VIP and bonus exp rates) to the player's client.
Call it after directly modifying `oPlayer.Level`, `oPlayer.userData.MasterLevel` or `oPlayer.userData.Resets`,
so the exp bar tooltip shows the rate the player really gets. `Player.DoReset` sends it by itself.

**Usage:**
```lua
-- Reward a reset from a custom event and refresh the exp tooltip
oPlayer.userData.Resets = oPlayer.userData.Resets + 1
Player.SendExpToolTip(oPlayer.Index)
```

---

### Player.SendPKLevel

```lua
Player.SendPKLevel(iPlayerIndex, btPKLevel)
```

> ⚠️ **Not available in s6** - This function does not exist in the s6 build.

**Parameters:**
- `iPlayerIndex` (int): Player object index
- `btPKLevel` (int): PK level to show, the same values as `oPlayer.PKLevel` (0-6, 3 is a normal player)

**Returns:** None

**Description:** Sends the player's PK level (the colour of the name) to the player's client and to the players around.
It only refreshes the clients - set `oPlayer.PKLevel` first, so the server works with the same level.

**Usage:**
```lua
-- Show a normal name colour after the script has set the level
oPlayer.PKLevel = 3
Player.SendPKLevel(oPlayer.Index, oPlayer.PKLevel)
```

---

### Player.SendTradeOkButton

```lua
Player.SendTradeOkButton(iPlayerIndex, btFlag)
```

**Parameters:**
- `iPlayerIndex` (int): Player object index
- `btFlag` (int): OK-button state sent to the client

**Returns:** None

**Description:** Sends the trade "OK" button state to the player's client, updating the
trade window. It only refreshes the client display - pair it with `Player.TradeOkButton`
when you drive the trade flow from script.

**Usage:**
```lua
Player.SendTradeOkButton(oPlayer.Index, 1)
```

---

### Player.SendTradeCancel

```lua
Player.SendTradeCancel(iPlayerIndex, btResult)
```

**Parameters:**
- `iPlayerIndex` (int): Player object index
- `btResult` (int): Reason code shown to the client

**Returns:** None

**Description:** Sends a trade cancel/result packet to the player's client. The result
code tells the client why the trade ended.

| Code | Meaning |
|------|---------|
| 0 | Canceled |
| 2 | Inventory full |
| 3 | Request canceled |
| 4 | Reinforced item |
| 5 | Request canceled |
| 6 | Pentagram limit exceeded |
| 7 | 255+ Errtels equipped |

**Usage:**
```lua
Player.SendTradeCancel(oPlayer.Index, 2)   -- inventory full
```

---

### Player.SendTradeResponse

```lua
Player.SendTradeResponse(bResponse, iPlayerIndex, szName, iLevel, iGuildNumber)
```

**Parameters:**
- `bResponse` (boolean): `true` to accept the trade request, `false` to decline
- `iPlayerIndex` (int): Player object index receiving the packet
- `szName` (string): Trade partner name
- `iLevel` (int): Trade partner level (Level + MasterLevel)
- `iGuildNumber` (int): Trade partner guild number

**Returns:** None

**Note:** Unlike the other `Player.*` helpers, the response flag comes first and the
player index second - keep the order shown above.

**Description:** Sends a trade-request response packet to the player's client, naming the
partner and their level and guild.

**Usage:**
```lua
Player.SendTradeResponse(true, oPlayer.Index, oPartner.Name, oPartner.Level, oPartner.GuildNumber)
```

---

### Player.TradeOkButton

```lua
Player.TradeOkButton(iPlayerIndex)
```

**Parameters:**
- `iPlayerIndex` (int): Player object index

**Returns:** None

**Description:** Runs the server-side trade "OK" action for the player, as if they pressed
OK in the trade window. Use it to advance a trade you manage from script.

**Usage:**
```lua
Player.TradeOkButton(oPlayer.Index)
```

---

### Player.TradeCancel

```lua
Player.TradeCancel(iPlayerIndex)
```

**Parameters:**
- `iPlayerIndex` (int): Player object index

**Returns:** None

**Description:** Cancels the player's active trade on the server and closes the trade
window.

**Usage:**
```lua
Player.TradeCancel(oPlayer.Index)
```

---

### Player.CheckItemAction

```lua
Player.CheckItemAction(oPlayer)
```

**Parameters:**
- `oPlayer` (object): Player object

**Returns:** int - `0` when the action is allowed, otherwise the reason it is not

**Description:** Runs the same guard chain every native item handler runs before it
touches the inventory. Anything that creates, deletes or moves items must call it
and give up on a non-zero result - without it an item can be duplicated by a
player who is, for example, mid-trade or logging out. It also normalises the
player's inventory pointer, so call it immediately before acting rather than once
at the top of a long handler.

| Value | `Enums.ItemActionBlock` | Meaning |
|-------|-------------------------|---------|
| 0 | `OK` | Allowed |
| 1 | `BAD_INDEX` | Not a connected player object |
| 2 | `SECURITY` | Security code or item lock not confirmed |
| 3 | `MAP_MOVE` | Moving to another map server |
| 4 | `LOGOUT` | Logging out |
| 5 | `PERSONAL_SHOP` | Personal shop open |
| 6 | `GREMORY_WAIT` | Gremory Case reward still pending in the database |
| 7 | `STORE_WAIT` | Personal store transaction still pending in the database |
| 8 | `BATTLE_CORE` | Joined Unity Battle on a BattleCore server |
| 9 | `IF_STATE` | Trade or NPC window open |
| 10 | `MINING` | Mining |
| 11 | `DUEL` | Duelling, reserved, requested or observing |
| 12 | `TRANSACTION` | Inventory transaction already in flight |

**Usage:**
```lua
if Player.CheckItemAction(oPlayer) ~= Enums.ItemActionBlock.OK then
	return
end

Inventory.Insert(oPlayer.Index, oItem)
```

---

### Player.CloseSet

```lua
Player.CloseSet(oPlayer, iCloseType)
```

**Parameters:**
- `oPlayer` (object): Player object (stObject)
- `iCloseType` (integer): How to close the client - an `Enums.CloseType` value

**Returns:** None

**Description:** Ends the player's game session server-side. Depending on `iCloseType`
the client is disconnected, sent back to character select, or sent back to the server
list. Mirrors the native `gObjCloseSet`.

| Value | `Enums.CloseType` | Effect |
|-------|-------------------|--------|
| 0 | `DISCONNECT` | Log out and disconnect (back to the login screen) |
| 1 | `SELECT_CHARACTER` | Close the game session, back to character select |
| 2 | `SELECT_SERVER` | Back to the server list |

**Usage:**
```lua
-- send the player back to character select
Player.CloseSet(oPlayer, Enums.CloseType.SELECT_CHARACTER)
```

---

### Player.SetShopSkin

```lua
Player.SetShopSkin(oPlayer, iMonster)
```

> ⚠️ **Not available in s6** - This function does not exist in the s6 build.

**Parameters:**
- `oPlayer` (object): Player object (stObject)
- `iMonster` (integer): Monster index the character shows - a `MonsterList.xml` index or a CustomMonster ID; `-1` takes the look off

**Returns:** `bool` - `true` when the look is set (or already was), `false` for an object that is not a player or an index outside -1 to 65534

**Description:** Gives the character the look of a monster, the way the Skin Shop's skins do. The player and everyone around see it at once.
It changes no stats and carries none of a transformation ring's effects; how the character moves and fights in it is up to the client, as `Player` in `SkinShop.xml` describes. While a ring or an event changes the character, theirs is shown, and the look comes back when it ends.
Chaos Castle never shows it.
The server keeps it for the session only and clears it when a character enters the game, so set it again once the character's own data has loaded.
A GameServer older than the Skin Shop has no such function; check `Player.SetShopSkin ~= nil` before the first call.

**Usage:**
```lua
-- Show the Panda (monster 503), later take the look off
Player.SetShopSkin(oPlayer, 503)
Player.SetShopSkin(oPlayer, -1)
```

---

## CashShop Namespace

### CashShop.ItemBuy

```lua
CashShop.ItemBuy(iPlayerIndex, iItemInfoGUID, iItemInfoID, iPrice, btCoinType, szDescription)
```

**Parameters:**
- `iPlayerIndex` (integer): Player index
- `iItemInfoGUID` (integer): Cash shop item-info GUID (`CashShopItemList.ItemInfoGUID`)
- `iItemInfoID` (integer): Cash shop item-info ID (`CashShopItemList.ItemInfoID`)
- `iPrice` (integer): Price charged
- `btCoinType` (integer): Currency type (`Enums.CoinType`)
- `szDescription` (string): Description/log text for the purchase

**Returns:** None

**Description:** Grants a cash shop item to the player by queuing the DataServer buy
request - the same path the native X-Shop uses. Typically called from an `onCashShop*`
callback (see [Callbacks](Callbacks#cash-shop-x-shop)) after custom validation, using the
ids from the `CashShopItemList` passed in.

**Usage:**
```lua
CashShop.ItemBuy(oPlayer.Index, oItemList.ItemInfoGUID, oItemList.ItemInfoID,
    oItemList.Price, oItemList.CoinType, "Custom grant")
```

---

## Coin Namespace

All four currencies behind one set of functions, numbered the way the config
files number them.

| Type | Currency | Held on |
|------|----------|---------|
| 0 | Zen | character |
| 1 | WCoin | account |
| 2 | Goblin Point | account |
| 3 | Ruud | character |

Zen and Ruud are character fields and are written straight away; WCoin and Goblin
Point go through the coin manager, which handles the account side. Either way the
client is updated for you - there is no separate "send" call.

### Coin.IsValidType

```lua
Coin.IsValidType(iCoinType)
```

**Parameters:**
- `iCoinType` (int): Currency type (0-3)

**Returns:** bool - `true` for a known currency

**Description:** Range check for a currency type, for validating a value that came
from a config file or from a packet.

---

### Coin.Get

```lua
Coin.Get(oPlayer, iCoinType)
```

**Parameters:**
- `oPlayer` (object): Player object
- `iCoinType` (int): Currency type (0-3)

**Returns:** number - current balance, `0` for an invalid player or currency

**Description:** Reads a balance. Use it for display; to decide whether something
is affordable use `Coin.Check`, which also refuses a player who is no longer
properly connected.

---

### Coin.Check

```lua
Coin.Check(oPlayer, iCoinType, iAmount)
```

**Parameters:**
- `oPlayer` (object): Player object
- `iCoinType` (int): Currency type (0-3)
- `iAmount` (int): Amount to test

**Returns:** bool - `true` when the player can pay

**Description:** Tests affordability without taking anything. An `iAmount` of `0`
or less is always affordable.

---

### Coin.Charge

```lua
Coin.Charge(oPlayer, iCoinType, iAmount)
```

**Parameters:**
- `oPlayer` (object): Player object
- `iCoinType` (int): Currency type (0-3)
- `iAmount` (int): Amount to take

**Returns:** bool - `true` when the amount was taken

**Description:** Takes the amount, but only when the balance covers it. A `false`
result means nothing was deducted, so it is safe to treat as "the player could not
pay" and stop there.

**Usage:**
```lua
-- Charge first, hand out the goods second - never the other way round
if Coin.Charge(oPlayer, 1, iPrice) == false then
	Message.Send(0, oPlayer.Index, 1, "Not enough " .. Coin.GetName(oPlayer, 1) .. ".")
	return
end

Inventory.Insert(oPlayer.Index, oItem)
```

---

### Coin.Add

```lua
Coin.Add(oPlayer, iCoinType, iAmount)
```

**Parameters:**
- `oPlayer` (object): Player object
- `iCoinType` (int): Currency type (0-3)
- `iAmount` (int): Amount to grant

**Returns:** bool - `true` when the amount was granted

**Description:** Grants currency. An `iAmount` of `0` or less does nothing and
reports success.

---

### Coin.GetName

```lua
Coin.GetName(oPlayer, iCoinType)
```

**Parameters:**
- `oPlayer` (object): Player object - decides the language
- `iCoinType` (int): Currency type (0-3)

**Returns:** string - currency name, empty for an invalid type

**Description:** The currency's name in the player's own language, so a message
about a price reads correctly for every client. Pair it with `Coin.Charge`
failures instead of hard-coding "Zen" or "WCoin" in a script.

---

## Combat Namespace

Combat-related functions.

### Combat.GetTopDamageDealer

```lua
Combat.GetTopDamageDealer(aTargetMonsterIndex)
```


**Parameters:**
- `aTargetMonsterIndex` (int): Monster object index

**Returns:** `int` - Player index who dealt most damage, or `-1` if none

**Description:** Returns player index who dealt most damage to specified monster.

**Usage:**
```lua
function onMonsterDie(oPlayer, oMonster)
    if oMonster ~= nil then
        local topPlayerIndex = Combat.GetTopDamageDealer(oMonster.Index)
        
        if topPlayerIndex >= 0 then
            -- Reward top damager
            Player.SetMoney(topPlayerIndex, 1000000, false)
            Message.Send(0, topPlayerIndex, 1, "Top damage bonus: 1kk zen!")
        end
    end
end
```

---

## Stats Namespace

Character stats and leveling.

### Stats.Set

```lua
Stats.Set(iPlayerIndex, iStatType, iStatValue, iStatAddType, iLevelUpPoint)
```


**Parameters:**
- `iPlayerIndex` (int): Player object index
- `iStatType` (int): Stat type (0=STR, 1=DEX, 2=VIT, 3=ENE, 4=CMD)
- `iStatValue` (int): Stat value to add
- `iStatAddType` (int): Add type (0=base stat, 1=additional stat)
- `iLevelUpPoint` (int): Level up points to use

**Returns:** None

**Description:** Adds to player's base or additional stats.

**Usage:**
```lua
-- Add 10 base STR
Stats.Set(iPlayerIndex, Enums.StatType.STRENGTH, 10, 0, 0)

-- Add 50 additional ENE (from items/buffs)
Stats.Set(iPlayerIndex, Enums.StatType.ENERGY, 50, 1, 0)
```

---

### Stats.SendUpdate

```lua
Stats.SendUpdate(iPlayerIndex, iStatType, iStatValue, iLevelUpPoint)
```


**Parameters:**
- `iPlayerIndex` (int): Player object index
- `iStatType` (int): Stat type
- `iStatValue` (int): New stat value
- `iLevelUpPoint` (int): Remaining level up points

**Returns:** None

**Description:** Sends stat update packet to player client.

**Usage:**
```lua
Stats.SendUpdate(iPlayerIndex, Enums.StatType.STRENGTH, 100, 0)
```

---

### Stats.LevelUp

```lua
Stats.LevelUp(oPlayer, i64AddExp, iMonsterType, szEventType)
```


**Parameters:**
- `oPlayer` (object): Player object (stObject)
- `i64AddExp` (UINT64): Experience points to add
- `iMonsterType` (int): Monster type (0 if not from monster)
- `szEventType` (string): Event type name

**Returns:** `bool` - `true` if level up occurred, `false` otherwise

**Description:** Adds experience points to player, handles level up if threshold reached.

**Usage:**
```lua
local oPlayer = Player.GetObjByIndex(iPlayerIndex)
if oPlayer ~= nil then
    Stats.LevelUp(oPlayer, 1000000, 0, "Quest")
end
```

---

## Inventory Namespace

Inventory management functions.

### Inventory.SendUpdate

```lua
Inventory.SendUpdate(iPlayerIndex, iInventoryPos)
```


**Parameters:**
- `iPlayerIndex` (int): Player object index
- `iInventoryPos` (int): Inventory slot position

**Returns:** None

**Description:** Sends update packet for single inventory slot.

**Usage:**
```lua
-- Update weapon slot
Inventory.SendUpdate(iPlayerIndex, 0)
```

---

### Inventory.SendDelete

```lua
Inventory.SendDelete(iPlayerIndex, iInventoryPos)
```


**Parameters:**
- `iPlayerIndex` (int): Player object index
- `iInventoryPos` (int): Inventory slot position

**Returns:** None

**Description:** Sends delete packet for inventory slot.

**Usage:**
```lua
Inventory.SendDelete(iPlayerIndex, 12)
```

---

### Inventory.SendList

```lua
Inventory.SendList(iPlayerIndex)
```


**Parameters:**
- `iPlayerIndex` (int): Player object index

**Returns:** None

**Description:** Sends complete inventory list packet to player.

**Usage:**
```lua
Inventory.SendList(iPlayerIndex)
```

---

### Inventory.HasSpace

```lua
Inventory.HasSpace(oPlayer, iItemHeight, iItemWidth)
```


**Parameters:**
- `oPlayer` (object): Player object (stObject)
- `iItemHeight` (int): Item height (1-4)
- `iItemWidth` (int): Item width (1-2)

**Returns:** `bool` - `true` if has space, `false` otherwise

**Description:** Checks if inventory has enough empty space for item of specified dimensions.

**Usage:**
```lua
local oPlayer = Player.GetObjByIndex(iPlayerIndex)
if oPlayer ~= nil then
    if Inventory.HasSpace(oPlayer, 2, 1) then
        -- Has space for 2x1 item
        Log.Add("Inventory has space")
    else
        Message.Send(0, iPlayerIndex, 0, "Inventory is full")
    end
end
```

---

### Inventory.Insert

```lua
Inventory.Insert(iPlayerIndex, oItem)
```


**Parameters:**
- `iPlayerIndex` (int): Player object index
- `oItem` (object): Item object (ItemInfo)

**Returns:** None

**Description:** Inserts item object into first available inventory slot.

**Usage:**
```lua
Inventory.Insert(iPlayerIndex, oItem)
```

---

### Inventory.InsertAt

```lua
Inventory.InsertAt(iPlayerIndex, oItem, btInventoryPos)
```


**Parameters:**
- `iPlayerIndex` (int): Player object index
- `oItem` (object): Item object (ItemInfo)
- `btInventoryPos` (BYTE): Inventory position

**Returns:** `BYTE` - Result code

**Description:** Inserts item at specific inventory position.

**Usage:**
```lua
local result = Inventory.InsertAt(iPlayerIndex, oItem, 12)
if result == 1 then
    Log.Add("Item inserted successfully")
end
```

---

### Inventory.Delete

```lua
Inventory.Delete(iPlayerIndex, iInventoryItemPos)
```


**Parameters:**
- `iPlayerIndex` (int): Player object index
- `iInventoryItemPos` (int): Inventory slot position

**Returns:** None

**Description:** Removes item from specified inventory position.

**Usage:**
```lua
Inventory.Delete(iPlayerIndex, 12)
Log.Add("Item deleted from slot 12")
```

---

### Inventory.SetSlot

```lua
Inventory.SetSlot(iPlayerIndex, iInventoryItemStartPos, btItemType)
```


**Parameters:**
- `iPlayerIndex` (int): Player object index
- `iInventoryItemStartPos` (int): Starting position
- `btItemType` (BYTE): Item type (use `0xFF` to clear)

**Returns:** None

**Description:** Sets inventory slot state. Use `0xFF` to clear slots occupied by item.

**Usage:**
```lua
-- Clear item slots starting at pos 12
Inventory.SetSlot(iPlayerIndex, 12, 0xFF)
```

---

### Inventory.ReduceDur

```lua
Inventory.ReduceDur(oPlayer, iInventoryItemPos, iDurabilityMinus)
```


**Parameters:**
- `oPlayer` (object): Player object (stObject)
- `iInventoryItemPos` (int): Inventory slot position
- `iDurabilityMinus` (int): Durability to subtract

**Returns:** `int` - Remaining durability

**Description:** Reduces item durability at specified inventory slot.

**Usage:**
```lua
local oPlayer = Player.GetObjByIndex(iPlayerIndex)
if oPlayer ~= nil then
    local remainingDur = Inventory.ReduceDur(oPlayer, 0, 1)
    Log.Add(string.format("Remaining durability: %d", remainingDur))
end
```

---

### Inventory.RectCheck

```lua
Inventory.RectCheck(iPlayerIndex, iX, iY, iWidth, iHeight)
```

**Parameters:**
- `iPlayerIndex` (int): Player object index
- `iX` (int): Left column of the rectangle, `0` to `7`
- `iY` (int): Top row of the rectangle, `0` based
- `iWidth` (int): Width in cells
- `iHeight` (int): Height in cells

**Returns:** `int` - The slot number of the top-left cell when the rectangle is
free, otherwise `255` or `254`

**Description:** Asks whether one exact rectangle of the main inventory grid is
empty. Unlike `Inventory.HasSpace`, which looks for anywhere an item would fit,
this checks the place you name, which is what you want when the player picked the
slot or when you are keeping items in a fixed layout.

The grid is 8 columns wide and `8 + 4 * m_InventoryExpansion` rows tall, counted
from the top-left of the main inventory, so `iX` and `iY` are grid coordinates and
not slot numbers. The value that comes back is a slot number, `12 + iY * 8 + iX`,
which is what `Inventory.InsertAt` and `Inventory.SetSlot` expect.

Two values mean failure and can never be a real slot: `255` when the rectangle
runs off the right edge or a cell in it is taken, and `254` when it runs past the
bottom of the inventory the player has unlocked.

**Usage:**
```lua
-- Is the 2x2 block at column 0, row 3 free?
local iPos = Inventory.RectCheck(iPlayerIndex, 0, 3, 2, 2)

if iPos < 254 then
    Inventory.InsertAt(iPlayerIndex, oItem, iPos)
end
```

---

## Item Namespace

Item information and creation functions.

### Item.IsValid

```lua
Item.IsValid(iItemId)
```


**Parameters:**
- `iItemId` (int): Item ID

**Returns:** `int` - `1` if valid, `0` otherwise

**Description:** Returns whether item ID is valid.

**Usage:**
```lua
local itemId = Helpers.MakeItemId(0, 0)
if Item.IsValid(itemId) == 1 then
    Log.Add("Valid item")
end
```

---

### Item.GetKindA

```lua
Item.GetKindA(iItemId)
```


**Parameters:**
- `iItemId` (int): Item ID

**Returns:** `int` - KindA category type

**Description:** Returns KindA attribute of specified item (primary category).

**Usage:**
```lua
local kindA = Item.GetKindA(Helpers.MakeItemId(0, 0))
if kindA == Enums.ItemKindA.WEAPON then
    Log.Add("This is a weapon")
end
```

---

### Item.GetKindB

```lua
Item.GetKindB(iItemId)
```


**Parameters:**
- `iItemId` (int): Item ID

**Returns:** `int` - KindB subcategory type

**Description:** Returns KindB attribute of specified item (secondary category/subtype).

**Usage:**
```lua
local kindB = Item.GetKindB(Helpers.MakeItemId(0, 0))
if kindB == Enums.ItemKindB.SWORD_KNIGHT then
    Log.Add("Knight sword")
end
```

---

### Item.GetAttr

```lua
Item.GetAttr(iItemId)
```


**Parameters:**
- `iItemId` (int): Item ID

**Returns:** `object` - Item attributes struct (ItemAttr)

**Description:** Returns structure containing all item attributes (width, height, durability, requirements, etc.).

**Usage:**
```lua
local itemId = Helpers.MakeItemId(0, 0)
local attr = Item.GetAttr(itemId)

if attr ~= nil then
    local itemName = attr:GetName()
    Log.Add(string.format("Item: %s", itemName))
    Log.Add(string.format("Size: %dx%d", attr.Width, attr.Height))
    Log.Add(string.format("Damage: %d-%d", attr.DamageMin, attr.DamageMax))
end
```

---

### Item.IsSocket

```lua
Item.IsSocket(iItemId)
```


**Parameters:**
- `iItemId` (int): Item ID

**Returns:** `bool` - `true` if socket item, `false` otherwise

**Description:** Returns whether item can have socket options.

**Usage:**
```lua
if Item.IsSocket(Helpers.MakeItemId(0, 0)) then
    Log.Add("Item supports sockets")
end
```

---

### Item.IsExcSocketAccessory

```lua
Item.IsExcSocketAccessory(iItemId)
```

> ⚠️ **Not available in s6** - This function does not exist in the s6 build.

**Parameters:**
- `iItemId` (int): Item ID

**Returns:** `bool` - `true` if excellent socket accessory, `false` otherwise

**Description:** Returns whether item is excellent socket accessory.

**Usage:**
```lua
if Item.IsExcSocketAccessory(itemId) then
    -- Handle excellent accessory
end
```

---

### Item.IsElemental

```lua
Item.IsElemental(iItemId)
```

> ⚠️ **Not available in s6** - This function does not exist in the s6 build.

**Parameters:**
- `iItemId` (int): Item ID

**Returns:** `bool` - `true` if elemental item, `false` otherwise

**Description:** Returns whether item is elemental type.

**Usage:**
```lua
if Item.IsElemental(itemId) then
    -- Handle elemental item
end
```

---

### Item.IsPentagram

```lua
Item.IsPentagram(iItemId)
```

> ⚠️ **Not available in s6** - This function does not exist in the s6 build.

**Parameters:**
- `iItemId` (int): Item ID

**Returns:** `bool` - `true` if pentagram, `false` otherwise

**Description:** Returns whether item is pentagram type.

**Usage:**
```lua
if Item.IsPentagram(itemId) then
    -- Handle pentagram
end
```

---

### Item.IsMasterPentagram

```lua
Item.IsMasterPentagram(iItemId)
```

> ⚠️ **Not available in s6** - This function does not exist in the s6 build.

**Parameters:**
- `iItemId` (int): Item ID

**Returns:** `bool` - `true` if master pentagram item, `false` otherwise

**Description:** Returns whether item is a master pentagram type.

**Usage:**
```lua
if Item.IsMasterPentagram(itemId) then
    -- Handle master pentagram
end
```

---

### Item.IsPentagramJewel

```lua
Item.IsPentagramJewel(iItemId)
```

> ⚠️ **Not available in s6** - This function does not exist in the s6 build.

**Parameters:**
- `iItemId` (int): Item ID

**Returns:** `bool` - `true` if pentagram jewel, `false` otherwise

**Description:** Returns whether item is a pentagram jewel.

**Usage:**
```lua
if Item.IsPentagramJewel(itemId) then
    -- Handle pentagram jewel
end
```

---

### Item.IsMasterPentagramJewel

```lua
Item.IsMasterPentagramJewel(iItemId)
```

> ⚠️ **Not available in s6** - This function does not exist in the s6 build.

**Parameters:**
- `iItemId` (int): Item ID

**Returns:** `bool` - `true` if master pentagram jewel, `false` otherwise

**Description:** Returns whether item is a master pentagram jewel.

**Usage:**
```lua
if Item.IsMasterPentagramJewel(itemId) then
    -- Handle master pentagram jewel
end
```

---

### Item.GetSetOption

```lua
Item.GetSetOption(iItemId)
```


**Parameters:**
- `iItemId` (int): Item ID

**Returns:** `int` - Set option index

**Description:** Generates ancient/set options and returns set index.

**Usage:**
```lua
local setIndex = Item.GetSetOption(itemId)
Log.Add(string.format("Set option: %d", setIndex))
```

---

### Item.GetRandomLevel

```lua
Item.GetRandomLevel(iMinLevel, iMaxLevel)
```


**Parameters:**
- `iMinLevel` (int): Minimum level
- `iMaxLevel` (int): Maximum level

**Returns:** `int` - Random item level

**Description:** Returns random item level between min and max range.

**Usage:**
```lua
local itemLevel = Item.GetRandomLevel(0, 9)  -- Random 0-9
Log.Add(string.format("Random level: %d", itemLevel))
```

---

### Item.Create

```lua
Item.Create(iPlayerIndex, stItemCreate)
```


**Parameters:**
- `iPlayerIndex` (int): Player object index
- `stItemCreate` (object): Item creation info (CreateItemInfo struct)

**Returns:** None

**Description:** Creates item based on CreateItemInfo structure. The behaviour depends on the `MapNumber` field of `CreateItemInfo`:

- **`MapNumber` 0–199** - normal map number. The item drops on the ground at coordinates (`X`, `Y`) on that map. Works in both s6 and s7+.
- **`MapNumber` 200+** *(s7+ only)* - special creation mode. The map coordinates are ignored and the value selects a specific system insertion path (inventory insert, mix system, event inventory, etc.). Use `Enums.ItemSerialCreateMapType` constants for these values.

**Usage:**
```lua
-- Drop item on the ground at player's position (s6 and s7+)
local itemInfo = CreateItemInfo.new()
itemInfo.MapNumber = oPlayer.MapNumber
itemInfo.X = oPlayer.X
itemInfo.Y = oPlayer.Y
itemInfo.ItemId = Helpers.MakeItemId(14, 13)  -- Jewel of Bless
itemInfo.ItemLevel = 0
itemInfo.Durability = 1
itemInfo.Option1 = 0
itemInfo.Option2 = 0
itemInfo.Option3 = 0
itemInfo.LootIndex = iPlayerIndex

Item.Create(iPlayerIndex, itemInfo)
```

```lua
-- Insert item into a specific inventory slot (s7+ only)
local itemInfo = CreateItemInfo.new()
itemInfo.MapNumber = Enums.ItemSerialCreateMapType.INVENTORY_INSERT
itemInfo.ItemId = Helpers.MakeItemId(14, 13)  -- Jewel of Bless
itemInfo.ItemLevel = 0
itemInfo.Durability = 1
itemInfo.Option1 = 0
itemInfo.Option2 = 0
itemInfo.Option3 = 0
itemInfo.LootIndex = iPlayerIndex

Item.Create(iPlayerIndex, itemInfo)
```

---

### Item.MakeRandomSet

```lua
Item.MakeRandomSet(iPlayerIndex, bGremoryCase, bDropMasterySet)
```


**Parameters:**
- `iPlayerIndex` (int): Player object index
- `bGremoryCase` (int): Gremory case flag
- `bDropMasterySet` (bool): Drop mastery set flag

**Returns:** None

**Description:** Generates random set item for player, drops under player or adds to Gremory case.

**Usage:**
```lua
-- Drop random set item on ground
Item.MakeRandomSet(iPlayerIndex, 0, false)

-- Add to Gremory case
Item.MakeRandomSet(iPlayerIndex, 1, false)
```

---

### Item.GetOverlapLimit

```lua
Item.GetOverlapLimit(iItemNum)
```

**Parameters:**
- `iItemNum` (int): Item number (`Type * 512 + Index`)

**Returns:** int - how many fit in one inventory slot, `0` when the item does not stack

**Description:** The stack limit for an item, so a script can split a reward into
the right number of slots instead of guessing. Mastery Horns keep their limit in a
separate table and are resolved from there.

**Usage:**
```lua
local iLimit = Item.GetOverlapLimit(iItemNum)

if iLimit == 0 then
	-- one slot per piece
end
```

---

## Monster Namespace

Monster management functions for reading monster data.

### Monster.GetAttr

```lua
Monster.GetAttr(iClass)
```

**Parameters:**
- `iClass` (int): Monster class ID

**Returns:** `MonsterAttr` - Monster attribute object, or `nil` if not found

**Description:** Returns the attribute table for a monster class. Provides access to stats, combat values, resistances and other configuration data for the given monster class ID.

> 📖 See [Monster Structure](Monster-Structure) for full `MonsterAttr` field reference.

**Usage:**
```lua
local attr = Monster.GetAttr(275) -- Kundun
if attr ~= nil then
    Log.Add(string.format("Kundun HP: %d, Defense: %d", attr.HP, attr.Defense))
    Log.Add(string.format("Name: %s", attr:GetName()))
end
```

---

### Monster.IsGroupRegenLiveBossState

```lua
Monster.IsGroupRegenLiveBossState(nGroupNumber)
```

**Parameters:**
- `nGroupNumber` (int): Monster group number from the regen system

**Returns:** `bool` - `true` while the group's boss is alive

**Description:** Reports whether the boss of a monster regeneration group is currently alive, so a script can gate spawns, gates or messages on it instead of tracking the kill itself.

**Usage:**
```lua
if Monster.IsGroupRegenLiveBossState(12) == false then
    Message.SendAll(1, "The guardian has fallen - the gate is open.")
end
```

---

## Event Namespace

Read-only access to the running state of the game's own events.

### Event.GetRemainTime

```lua
Event.GetRemainTime(iEventType)
```

**Parameters:**
- `iEventType` (int): Event type id

**Returns:** `int` - Seconds left in the current stage, or 0 when the event is not running

**Usage:**
```lua
local iLeft = Event.GetRemainTime(1)
if iLeft > 0 then
    Message.SendAll(1, string.format("Event ends in %d seconds.", iLeft))
end
```

---

## NPC Namespace

Two raw sends on the NPC talk channel. Both are answers to a player having opened
an NPC, so they belong inside [onNpcTalk](Callbacks#onnpctalk), and both are
dropped silently when the player is no longer connected.

Both send a packet and nothing else - no interface state, no target NPC, nothing
loaded on the server. For the game's own NPC windows use `NpcType` in
`MonsterList.xml` or a `ShopList.xml` row, and return `0` from `onNpcTalk` - see
[A talking NPC](CustomMonsters-Adding#a-talking-npc).

### NPC.SendTalkResult

```lua
NPC.SendTalkResult(iPlayerIndex, iResultType)
```

**Parameters:**
- `iPlayerIndex` (int): Player object index
- `iResultType` (int): Which of the client's built-in NPC windows to open

**Returns:** None

**Description:** Sends the answer the server sends for its own NPCs, and the client
opens the window that number names - `2` is the warehouse, and the rest are the
numbers the built-in NPC handlers use.

The window has no server behind it. A warehouse opened this way holds no items and
every move into it is refused - setting the interface state by hand (`SetIfState`)
does not help, since the server also checks that the warehouse was really loaded. Use
it only for a window that needs nothing from the server.

**Usage:** not for the game's own windows - a warehouse NPC is one `MonsterList.xml`
line plus its spot in `MonsterSpawn.xml`, and the server opens it with everything
behind it:
```xml
<Monster Index="2493" IsTrap="0" IsNpc="1" NpcType="2" Name="Warehouse Keeper" Level="2" ... />
```

---

### NPC.SendDialog

```lua
NPC.SendDialog(iPlayerIndex, iNpcClass)
```

**Parameters:**
- `iPlayerIndex` (int): Player object index
- `iNpcClass` (int): NPC class whose dialog the client should open

**Returns:** None

**Description:** Opens the client's own dialog window for that NPC class. The
client fills it from its data files, so the class decides what the player reads
and it does not have to match the NPC actually standing in front of them - point
it at a class whose dialog says what you want.

**Usage:**
```lua
-- Show the dialog the client keeps for class 235
NPC.SendDialog(oPlayer.Index, 235)
```

---

## ItemBag Namespace

Item bag system functions.

### ItemBag.Add

```lua
ItemBag.Add(iBagType, iParam1, iParam2, strFileName)
```


**Parameters:**
- `iBagType` (int): Bag type (0=DROP, 1=INVENTORY, 2=MONSTER, 3=EVENT)
- `iParam1` (int): Parameter 1 (depends on bag type)
- `iParam2` (int): Parameter 2 (depends on bag type)
- `strFileName` (string): Bag file name (without .txt extension)

**Returns:** None

**Description:** Loads item bag configuration file.

**Bag Types:**
- **0 (DROP):** Drop from ground item
  - `iParam1`: Item ID
  - `iParam2`: Item level
- **1 (INVENTORY):** Open from inventory item
  - `iParam1`: Item ID
  - `iParam2`: Item level
- **2 (MONSTER):** Drop from monster
  - `iParam1`: Monster class
  - `iParam2`: Map number (0 = all maps)
- **3 (EVENT):** Event reward
  - `iParam1`: Event ID
  - `iParam2`: Event level

**Usage:**
```lua
-- Drop bag for Luck Box item
ItemBag.Add(0, Helpers.MakeItemId(14, 11), 0, 'Item_(14,11,0)_Luck_Box')

-- Inventory bag for Red Ribbon Box
ItemBag.Add(1, Helpers.MakeItemId(12, 32), 0, 'Item_(12,32,0)_Red_Ribbon_Box')

-- Monster bag for Dark Elf (class 340)
ItemBag.Add(2, 340, 0, 'Monster_(340)_Dark_Elf')

-- Event bag for Chaos Castle level 1 reward
ItemBag.Add(3, 14, 1, 'Event_ChaosCastle(1)_Reward')
```

---

### ItemBag.CreateItem

```lua
ItemBag.CreateItem(iPlayerIndex, stBagItem)
```


**Parameters:**
- `iPlayerIndex` (int): Player object index
- `stBagItem` (object): Bag item struct (BagItem)

**Returns:** None

**Description:** Creates and drops item from item bag structure.

**Usage:**
```lua
ItemBag.CreateItem(iPlayerIndex, bagItemStruct)
```

---

### ItemBag.Use
```lua
ItemBag.Use(playerIndex, bagType, param1, param2)
```

**Parameters:**
- `playerIndex` (int): Player object index
- `bagType` (int): Type of item bag (use Enums.ItemBagType)
- `param1` (int): Depends on bag type (see below)
- `param2` (int): Depends on bag type (see below)

**Returns:** None

**Description:** Use item bags to give items to player. The item must be registered as a bag in ItemBagScript.lua.

---

## Bag Types

### DROP - Use Item Bag (Drop on Ground)
```lua
ItemBag.Use(oPlayer.Index, Enums.ItemBagType.DROP, itemId, itemLevel)
```
Uses an item that is registered as a bag. Contents drop at player's position.

**Example:**
```lua
-- Use item 14/13 (registered as bag) - drops contents on ground
ItemBag.Use(oPlayer.Index, Enums.ItemBagType.DROP, 14, 13)
```

---

### INVENTORY - Use Item Bag (Give to Inventory)
```lua
ItemBag.Use(oPlayer.Index, Enums.ItemBagType.INVENTORY, itemId, itemLevel)
```
Uses an item that is registered as a bag. Contents go to player's inventory.

**Example:**
```lua
-- Use item 14/13 (registered as bag) - gives contents to inventory
ItemBag.Use(oPlayer.Index, Enums.ItemBagType.INVENTORY, 14, 13)
```

---

### MONSTER - Drop Monster Loot
```lua
ItemBag.Use(oPlayer.Index, Enums.ItemBagType.MONSTER, monsterClass, oPlayer.Index)
```
Drops loot from specific monster type.

**Example:**
```lua
-- Drop Golden Goblin loot
ItemBag.Use(oPlayer.Index, Enums.ItemBagType.MONSTER, 53, oPlayer.Index)
```

---

### EVENT - Event Bag
```lua
ItemBag.Use(oPlayer.Index, Enums.ItemBagType.EVENT, eventBagId, oPlayer.Index)
```
Uses event-specific bag from ItemBagScript.lua.

**Example:**
```lua
ItemBag.Use(oPlayer.Index, Enums.ItemBagType.EVENT, 300, oPlayer.Index)
```

---

## Simple Examples

**Use reward box item (drop contents):**
```lua
function UseRewardBox(oPlayer)
    local boxItemId = 14
    local boxLevel = 13
    ItemBag.Use(oPlayer.Index, Enums.ItemBagType.DROP, boxItemId, boxLevel)
    Message.Send(0, oPlayer.Index, 0, "Reward box opened!")
end
```

**Use reward box item (to inventory):**
```lua
function UseRewardBox(oPlayer)
    local boxItemId = 14
    local boxLevel = 13
    ItemBag.Use(oPlayer.Index, Enums.ItemBagType.INVENTORY, boxItemId, boxLevel)
    Message.Send(0, oPlayer.Index, 0, "Rewards received!")
end
```

**Event reward:**
```lua
function GiveEventReward(oPlayer)
    ItemBag.Use(oPlayer.Index, Enums.ItemBagType.EVENT, 500, oPlayer.Index)
    Message.Send(0, oPlayer.Index, 0, "Event reward received!")
end
```

**Drop boss loot:**
```lua
function DropBossLoot(oPlayer, bossClass)
    ItemBag.Use(oPlayer.Index, Enums.ItemBagType.MONSTER, bossClass, oPlayer.Index)
end
```

---

**Note:** For DROP and INVENTORY types, the item (itemId + itemLevel) must be registered as a bag in ItemBagScript.lua.

---

## Buff Namespace

Buff management functions.

### Buff.Add

```lua
Buff.Add(oPlayer, iBuffIndex, EffectType1, EffectValue1, EffectType2, EffectValue2, iBuffDuration, BuffSendValue, nAttackerIndex)
```


**Parameters:**
- `oPlayer` (object): Player object (stObject)
- `iBuffIndex` (int): Buff index
- `EffectType1` (BYTE): Effect type 1
- `EffectValue1` (int): Effect value 1
- `EffectType2` (BYTE): Effect type 2
- `EffectValue2` (int): Effect value 2
- `iBuffDuration` (int): Duration in seconds
- `BuffSendValue` (WORD): Send value
- `nAttackerIndex` (int): Attacker index

**Returns:** None

**Description:** Adds buff effect to player with specified parameters.

**Usage:**
```lua
local oPlayer = Player.GetObjByIndex(iPlayerIndex)
if oPlayer ~= nil then
    Buff.Add(oPlayer, buffIndex, 0, 100, 0, 0, 60, 0, -1)
end
```

---

### Buff.AddCashShop

```lua
Buff.AddCashShop(oPlayer, wItemID, iBuffDuration)
```


**Parameters:**
- `oPlayer` (object): Player object (stObject)
- `wItemID` (WORD): Cash shop item ID
- `iBuffDuration` (int): Duration in seconds

**Returns:** None

**Description:** Adds buff effect from cash shop item usage.

**Usage:**
```lua
local oPlayer = Player.GetObjByIndex(iPlayerIndex)
if oPlayer ~= nil then
    Buff.AddCashShop(oPlayer, itemID, 3600)  -- 1 hour buff
end
```

---

### Buff.AddItem

```lua
Buff.AddItem(oPlayer, iBuffIndex)
```


**Parameters:**
- `oPlayer` (object): Player object (stObject)
- `iBuffIndex` (int): Buff index

**Returns:** None

**Description:** Adds item-based buff to player.

**Usage:**
```lua
local oPlayer = Player.GetObjByIndex(iPlayerIndex)
if oPlayer ~= nil then
    Buff.AddItem(oPlayer, buffIndex)
end
```

---

### Buff.Remove

```lua
Buff.Remove(oPlayer, iBuffIndex)
```


**Parameters:**
- `oPlayer` (object): Player object (stObject)
- `iBuffIndex` (int): Buff index

**Returns:** None

**Description:** Removes specified buff from player if active.

**Usage:**
```lua
local oPlayer = Player.GetObjByIndex(iPlayerIndex)
if oPlayer ~= nil then
    Buff.Remove(oPlayer, buffIndex)
end
```

---

### Buff.CheckUsed

```lua
Buff.CheckUsed(oPlayer, iBuffIndex)
```


**Parameters:**
- `oPlayer` (object): Player object (stObject)
- `iBuffIndex` (int): Buff index

**Returns:** `bool` - `true` if buff is active, `false` otherwise

**Description:** Returns whether player has specified buff active.

**Usage:**
```lua
local oPlayer = Player.GetObjByIndex(iPlayerIndex)
if oPlayer ~= nil then
    if Buff.CheckUsed(oPlayer, buffIndex) then
        Log.Add("Buff is active")
    end
end
```

---

## Skill Namespace

Skill usage functions.

### Skill.UseDuration

```lua
Skill.UseDuration(oPlayer, oTarget, TargetXPos, TargetYPos, iPlayerDirection, iMagicNumber)
```


**Parameters:**
- `oPlayer` (object): Player object (stObject) using skill
- `oTarget` (object): Target object (stObject)
- `TargetXPos` (int): Target X position
- `TargetYPos` (int): Target Y position
- `iPlayerDirection` (int): Player direction
- `iMagicNumber` (int): Magic/skill number

**Returns:** None

**Description:** Uses duration-based skill on target.

**Usage:**
```lua
local oPlayer = Player.GetObjByIndex(iPlayerIndex)
local oTarget = Player.GetObjByIndex(targetIndex)

if oPlayer ~= nil and oTarget ~= nil then
    Skill.UseDuration(oPlayer, oTarget, oTarget.X, oTarget.Y, oPlayer.Dir, magicNumber)
end
```

---

### Skill.UseNormal

```lua
Skill.UseNormal(oPlayer, oTarget, iMagicNumber)
```


**Parameters:**
- `oPlayer` (object): Player object (stObject) using skill
- `oTarget` (object): Target object (stObject)
- `iMagicNumber` (int): Magic/skill number

**Returns:** None

**Description:** Uses instant skill on target.

**Usage:**
```lua
local oPlayer = Player.GetObjByIndex(iPlayerIndex)
local oTarget = Player.GetObjByIndex(targetIndex)

if oPlayer ~= nil and oTarget ~= nil then
    Skill.UseNormal(oPlayer, oTarget, magicNumber)
end
```

---

## Viewport Namespace

Viewport management functions.

### Viewport.Create

```lua
Viewport.Create(oPlayer)
```


**Parameters:**
- `oPlayer` (object): Player object (stObject)

**Returns:** None

**Description:** Creates viewport for player, shows surrounding objects.

**Usage:**
```lua
local oPlayer = Player.GetObjByIndex(iPlayerIndex)
if oPlayer ~= nil then
    Viewport.Create(oPlayer)
end
```

---

### Viewport.Destroy

```lua
Viewport.Destroy(oPlayer)
```


**Parameters:**
- `oPlayer` (object): Player object (stObject)

**Returns:** None

**Description:** Destroys viewport for player, hides surrounding objects.

**Usage:**
```lua
local oPlayer = Player.GetObjByIndex(iPlayerIndex)
if oPlayer ~= nil then
    Viewport.Destroy(oPlayer)
end
```

---

## Move Namespace

Movement and teleportation functions.

### Move.Gate

```lua
Move.Gate(iPlayerIndex, iGateIndex)
```


**Parameters:**
- `iPlayerIndex` (int): Player object index
- `iGateIndex` (int): Gate index from gate configuration

**Returns:** `bool` - `true` if successful, `false` otherwise

**Description:** Teleports player through specified gate index.

**Usage:**
```lua
if Move.Gate(iPlayerIndex, 17) then
    Log.Add("Player moved through gate")
else
    Message.Send(0, iPlayerIndex, 0, "Cannot use gate")
end
```

---

### Move.ToMap

```lua
Move.ToMap(iTargetObjectIndex, iMapNumber, PosX, PosY)
```


**Parameters:**
- `iTargetObjectIndex` (int): Target object index (player or monster)
- `iMapNumber` (int): Target map number
- `PosX` (BYTE): Target X coordinate
- `PosY` (BYTE): Target Y coordinate

**Returns:** None

**Description:** Teleports player or monster to specified map and coordinates.

**Usage:**
```lua
-- Teleport to Lorencia
Move.ToMap(iPlayerIndex, 0, 130, 130)

-- Teleport to Devias
Move.ToMap(iPlayerIndex, 2, 220, 70)
```

---

### Move.Warp

```lua
Move.Warp(iTargetObjectIndex, PosX, PosY)
```


**Parameters:**
- `iTargetObjectIndex` (int): Target object index (player or monster)
- `PosX` (BYTE): Target X coordinate
- `PosY` (BYTE): Target Y coordinate

**Returns:** None

**Description:** Teleports player or monster within current map.

**Usage:**
```lua
-- Warp within current map
Move.Warp(iPlayerIndex, 150, 150)
```

---

## Party Namespace

Party system functions.

### Party.GetCount

```lua
Party.GetCount(iPartyNumber)
```


**Parameters:**
- `iPartyNumber` (int): Party number

**Returns:** `int` - Number of members in party

**Description:** Returns number of members in specified party.

**Usage:**
```lua
local oPlayer = Player.GetObjByIndex(iPlayerIndex)
if oPlayer ~= nil and oPlayer.PartyNumber >= 0 then
    local memberCount = Party.GetCount(oPlayer.PartyNumber)
    Log.Add(string.format("Party has %d members", memberCount))
end
```

---

### Party.GetMember

```lua
Party.GetMember(iPartyNumber, iArrayIndex)
```


**Parameters:**
- `iPartyNumber` (int): Party number
- `iArrayIndex` (int): Array index (1=leader, 2-5=members)

**Returns:** `int` - Player index

**Description:** Returns player index from party at specified position. Index 1 is always the party leader.

**Usage:**
```lua
local oPlayer = Player.GetObjByIndex(iPlayerIndex)
if oPlayer ~= nil and oPlayer.PartyNumber >= 0 then
    -- Get party leader
    local leaderIndex = Party.GetMember(oPlayer.PartyNumber, 1)
    local oLeader = Player.GetObjByIndex(leaderIndex)
    
    if oLeader ~= nil then
        Log.Add(string.format("Party leader: %s", oLeader.Name))
    end
    
    -- Get all party members
    local memberCount = Party.GetCount(oPlayer.PartyNumber)
    for i = 1, memberCount do
        local memberIndex = Party.GetMember(oPlayer.PartyNumber, i)
        local oMember = Player.GetObjByIndex(memberIndex)
        if oMember ~= nil then
            Log.Add(string.format("Member %d: %s", i, oMember.Name))
        end
    end
end
```

---

## DB Namespace

Database queries, in two pairs:

- `DB.QueryDS` and `DB.QueryJS` send your own SQL text. The values go as arguments to the `?` marks of the text.
- `DB.CallDS` and `DB.CallJS` call a stored procedure by its name with the values as its parameters. The DataServer builds the call for its database engine (MSSQL or MySQL), so the same script works on both.

`DS` goes to the DataServer and its CharacterDB (MuOnline). `JS` goes to the JoinServer and its AccountDB (MuOnline, or Me_MuOnline when the accounts are shared).

All four are asynchronous: the result arrives later in `onDSDBQueryReceive` or `onJSDBQueryReceive`, matched by `iQueryNumber`. Name the query numbers once in `Defines\Enums.lua`: `Enums.QueryDS` (range 1000-1999) and `Enums.QueryJS` (range 2000-2999), for both kinds of query.

**Which one to use:**

| | `DB.QueryDS` / `DB.QueryJS` | `DB.CallDS` / `DB.CallJS` |
|---|---|---|
| Sends | your SQL text | the name of a stored procedure |
| Needs a procedure in the database | no | yes |
| The same script on MSSQL and MySQL | no, the text is written in the SQL of the engine | yes |
| Another database (`BattleCore.dbo.X`), the RETURN value or an OUTPUT parameter of a procedure, several statements | yes (several statements on MSSQL only) | no |
| A value a player typed | safe as an argument to a `?`, never put it into the text with `string.format` | safe, it goes as a parameter |

**Rules for all four:**
- Up to 16 arguments after the text or the name: `nil` (NULL), boolean (1 or 0), integer, number, string (up to 256 bytes).
- They return `false` when nothing was sent, and the GameServer logs the reason as `[Lua Error] DB.QueryDS(...)` (or the name of the other function).
- The result is the first result set that has columns: the row count of a statement before it (an `UPDATE` without `SET NOCOUNT ON`) is skipped. A query with no rows arrives as one call with `oRow` nil.
- A database error, or a query the DataServer or the JoinServer refuses, gets no callback. The refusal is logged there as `[LuaQuery] DB.QueryDS rejected` (or the name of the other function), the database error as an SQL error.
- The GameServer and the DataServer must be from the same release: since 22.13.0 the four functions share one packet.

### DB.QueryDS

```lua
DB.QueryDS(iPlayerIndex, iQueryNumber, szQuery, ...)
```


**Parameters:**
- `iPlayerIndex` (int): Player object index, it comes back in the callback (`-1` for a query that belongs to no player)
- `iQueryNumber` (int): Query identifier (use to match responses)
- `szQuery` (string): SQL text for the CharacterDB (MuOnline), up to 1023 bytes; each `?` outside quotes and comments takes the next argument
- `...`: Up to 16 arguments, one for each `?`, in their order

**Returns:** `boolean` - `false` when the query was not sent (empty text, 1024 bytes or more, a zero byte in the text, more than 16 arguments, a string argument over 256 bytes, or an argument of another type such as a table); the reason is in the GameServer log

**Description:** Sends the SQL text to the DataServer database. Without arguments the text runs as it is. With arguments it runs as a prepared query and each value is bound to its `?`, so a value typed by a player cannot change the query and needs no quotes. Give exactly one argument for each `?`: with fewer the database refuses the query, and MySQL refuses more as well (MSSQL ignores the extra ones). Write the text in the SQL of the engine the DataServer uses; on MySQL the text is a single statement. Results arrive in `onDSDBQueryReceive`.

**Usage:**
```lua
-- the value goes as an argument to ?, no quotes and no string.format
local playerName = "TestPlayer"
DB.QueryDS(iPlayerIndex, 1001, "SELECT Name, cLevel, Money FROM Character WHERE Name = ?", playerName)

-- several statements (MSSQL), the result is the SELECT; Custom_Kills is your table
DB.QueryDS(iPlayerIndex, 1002, "UPDATE Custom_Kills SET Kills = Kills + 1 WHERE Name = ?; SELECT Kills FROM Custom_Kills WHERE Name = ?", playerName, playerName)

-- Handle results in callback: one call per column per row
function onDSDBQueryReceive(iUserIndex, iQueryNumber, btIsLastPacket, iCurrentRow, btColumnCount, btCurrentPacket, oRow)
    if iQueryNumber == 1001 and oRow ~= nil then
        local columnName = oRow:GetColumnName()
        local value = oRow:GetValue()
        Log.Add(string.format("%s = %s", columnName, value))
    end
end
```

> Do not build the text with `string.format` from a value a player typed: a quote in the value changes the query (SQL injection). Pass the value as an argument to a `?`.

---

### DB.QueryJS

```lua
DB.QueryJS(iPlayerIndex, iQueryNumber, szQuery, ...)
```


**Parameters:** as `DB.QueryDS`, but `szQuery` is SQL text for the AccountDB (the JoinServer database: MuOnline, or Me_MuOnline when the accounts are shared)

**Returns:** `boolean` - `false` when the query was not sent; the reason is in the GameServer log

**Description:** Sends the SQL text to the JoinServer database, with the same rules as `DB.QueryDS`. Results arrive in `onJSDBQueryReceive`.

**Usage:**
```lua
local accountId = "admin"
DB.QueryJS(iPlayerIndex, 2001, "SELECT memb_guid FROM MEMB_INFO WHERE memb___id = ?", accountId)

-- Handle results in callback
function onJSDBQueryReceive(iUserIndex, iQueryNumber, btIsLastPacket, iCurrentRow, btColumnCount, btCurrentPacket, oRow)
    if iQueryNumber == 2001 and oRow ~= nil then
        local columnName = oRow:GetColumnName()
        local value = oRow:GetValue()
        Log.Add(string.format("%s = %s", columnName, value))
    end
end
```

---

### DB.CallDS

```lua
DB.CallDS(iPlayerIndex, iQueryNumber, szProcedure, ...)
```


**Parameters:**
- `iPlayerIndex` (int): Player object index, it comes back in the callback (`-1` for a call that belongs to no player)
- `iQueryNumber` (int): Query identifier (use to match responses)
- `szProcedure` (string): Name of a stored procedure in the CharacterDB (MuOnline): letters, digits and `_` only, without `dbo.` or a database name, up to 63 characters
- `...`: Up to 16 arguments, in the order of the procedure's parameters

**Returns:** `boolean` - `false` when the call was not sent (empty or too long name, more than 16 arguments, a string over 256 bytes, or an argument of another type such as a table); the reason is in the GameServer log

**Description:** Calls a stored procedure of the DataServer database. The arguments travel as parameters, so a value typed by a player cannot change the call, and the DataServer builds the call for its database engine (MSSQL or MySQL). On MSSQL, trailing parameters that have a default in the procedure may be left out. Results arrive in `onDSDBQueryReceive`. Added in 22.1.1.3 T (2026-11-12).

**Usage:**
```sql
-- once, on the MuOnline database: the procedure the script calls
CREATE PROCEDURE dbo.Custom_GetCharacter
	@Name varchar(10)
AS
BEGIN
	SET NOCOUNT ON;
	SELECT Name, cLevel, Money FROM Character WHERE Name = @Name;
END
```

```lua
-- the value goes as a parameter, no string.format
local playerName = "TestPlayer"
DB.CallDS(iPlayerIndex, 1001, "Custom_GetCharacter", playerName)

-- Handle results in callback: one call per column per row
function onDSDBQueryReceive(iUserIndex, iQueryNumber, btIsLastPacket, iCurrentRow, btColumnCount, btCurrentPacket, oRow)
    if iQueryNumber == 1001 and oRow ~= nil then
        local columnName = oRow:GetColumnName()
        local value = oRow:GetValue()
        Log.Add(string.format("%s = %s", columnName, value))
    end
end
```

---

### DB.CallJS

```lua
DB.CallJS(iPlayerIndex, iQueryNumber, szProcedure, ...)
```


**Parameters:** as `DB.CallDS`, but `szProcedure` names a stored procedure of the AccountDB (the JoinServer database: MuOnline, or Me_MuOnline when the accounts are shared)

**Returns:** `boolean` - `false` when the call was not sent; the reason is in the GameServer log

**Description:** Calls a stored procedure of the JoinServer database with the arguments as parameters. Results arrive in `onJSDBQueryReceive`. Added in 22.1.1.3 T (2026-11-13).

**Usage:**
```lua
-- Custom_GetAccountGuid is your procedure on the AccountDB:
-- SELECT memb_guid FROM MEMB_INFO WHERE memb___id = @AccountID
local accountId = "admin"
DB.CallJS(iPlayerIndex, 2001, "Custom_GetAccountGuid", accountId)
```

**See:** [Database-Structures](Database-Structures) for detailed query examples

---

### History of the DB functions

- **22.1.1.3 T:** `DB.CallDS` added on 2026-11-12 and `DB.CallJS` on 2026-11-13. This release described `DB.QueryDS` and `DB.QueryJS` as deprecated.
- **22.13.0** (2026-11-17): `DB.QueryDS` and `DB.QueryJS` are not deprecated: the two pairs stay, the Query functions for your own SQL and the Call functions for procedures. The Query functions take arguments for the `?` marks of the text and return `false` when nothing was sent (before, they took only the text and returned nothing). A text of 1024 bytes or more is refused (before, it was sent broken). In all four, the row count of a statement before the first result set with columns is skipped (before, such a query delivered an empty result). The four functions share one packet, so the GameServer and the DataServer must be from the same release.

---

## Message Namespace

Message and notification functions.

### Message.Send

```lua
Message.Send(iPlayerIndex, aTargetIndex, btType, szMessage)
```


**Parameters:**
- `iPlayerIndex` (int): Player index (use 0 for system messages)
- `aTargetIndex` (int): Target index (`-1` for all players, specific index for single player)
- `btType` (BYTE): Message type:
  - `0` = Golden text center screen
  - `1` = Blue text left side
  - `2` = Green text, guild notice
  - `3` = Red text left side
- `szMessage` (string): Message text

**Returns:** None

**Description:** Sends notice message to player(s).

**Usage:**
```lua
-- Send to single player (normal)
Message.Send(0, iPlayerIndex, 0, "Hello player!")

-- Send to all players (golden)
Message.Send(0, -1, 1, "Server restart in 5 minutes!")

-- Send to single player (blue)
Message.Send(0, iPlayerIndex, 2, "Quest completed!")
```

---

## Timer Namespace

Timer and tick functions.

### Timer.GetTick

```lua
Timer.GetTick()
```


**Returns:** `ULONGLONG` - Milliseconds since system boot

**Description:** Returns milliseconds since system boot. Used for cooldown calculations.

**Usage:**
```lua
local currentTick = Timer.GetTick()

-- Check if 30 seconds passed
if (currentTick - lastActionTick) >= 30000 then
    Log.Add("30 seconds passed")
end
```

---

## ActionTick Namespace

Player action timer/cooldown management.

### ActionTick.Get

```lua
ActionTick.Get(iPlayerIndex, iTimerIndex)
```


**Parameters:**
- `iPlayerIndex` (int): Player object index
- `iTimerIndex` (int): Timer index (0-2)

**Returns:** `ULONGLONG` - Tick count value, or `0` if invalid

**Description:** Gets tick count value from player's action timer by index.

**Usage:**
```lua
local lastTeleportTick = ActionTick.Get(iPlayerIndex, 0)

if (Timer.GetTick() - lastTeleportTick) >= 30000 then
    Log.Add("Ready to teleport")
end
```

---

### ActionTick.Set

```lua
ActionTick.Set(iPlayerIndex, iTimerIndex, tickValue, [timerName])
```


**Parameters:**
- `iPlayerIndex` (int): Player object index
- `iTimerIndex` (int): Timer index (0-2)
- `tickValue` (ULONGLONG): Tick count value to set
- `timerName` (string, optional): Timer name for debugging

**Returns:** `bool` - `true` if successful, `false` otherwise

**Description:** Sets tick count value for player's action timer by index.

**Usage:**
```lua
-- Without name
ActionTick.Set(iPlayerIndex, 0, Timer.GetTick())

-- With name (for debugging)
ActionTick.Set(iPlayerIndex, 0, Timer.GetTick(), "Teleport")
ActionTick.Set(iPlayerIndex, 1, Timer.GetTick(), "Potion")
ActionTick.Set(iPlayerIndex, 2, Timer.GetTick(), "Buff")
```

---

### ActionTick.GetName

```lua
ActionTick.GetName(iPlayerIndex, iTimerIndex)
```


**Parameters:**
- `iPlayerIndex` (int): Player object index
- `iTimerIndex` (int): Timer index (0-2)

**Returns:** `string` - Timer name, or empty string if not set

**Description:** Gets name of player's action timer by index for debugging.

**Usage:**
```lua
local tickName = ActionTick.GetName(iPlayerIndex, 0)
Log.Add(string.format("Timer 0: %s", tickName))
```

---

### ActionTick.Clear

```lua
ActionTick.Clear(iPlayerIndex, iTimerIndex)
```


**Parameters:**
- `iPlayerIndex` (int): Player object index
- `iTimerIndex` (int): Timer index (0-2)

**Returns:** `bool` - `true` if successful, `false` otherwise

**Description:** Clears player's action timer, resets name and tick value to 0.

**Usage:**
```lua
-- Clear all timers on player disconnect
for i = 0, 2 do
    ActionTick.Clear(iPlayerIndex, i)
end
```

---

## Scheduler Namespace

Event scheduler system functions.

### Scheduler.LoadFromXML

```lua
Scheduler.LoadFromXML(szXmlEventFileName)
```


**Parameters:**
- `szXmlEventFileName` (string): XML event file name (without path/extension)

**Returns:** `bool` - `true` if successful, `false` otherwise

**Description:** Loads event configuration from XML file.

**Usage:**
```lua
Scheduler.LoadFromXML("Events")
```

---

### Scheduler.GetEventCount

```lua
Scheduler.GetEventCount()
```


**Returns:** `int` - Number of loaded events

**Description:** Returns number of loaded events in scheduler.

**Usage:**
```lua
local eventCount = Scheduler.GetEventCount()
Log.Add(string.format("Loaded %d events", eventCount))
```

---

### Scheduler.CheckEventNotices

```lua
Scheduler.CheckEventNotices(currentTick)
```


**Parameters:**
- `currentTick` (ULONGLONG): Current tick count

**Returns:** None

**Description:** Checks and triggers event notices based on current time.

**Usage:**
```lua
Scheduler.CheckEventNotices(Timer.GetTick())
```

---

### Scheduler.CheckEventStarts

```lua
Scheduler.CheckEventStarts(currentTick)
```


**Parameters:**
- `currentTick` (ULONGLONG): Current tick count

**Returns:** None

**Description:** Checks and triggers event starts based on current time.

**Usage:**
```lua
Scheduler.CheckEventStarts(Timer.GetTick())
```

---

### Scheduler.CheckEventEnds

```lua
Scheduler.CheckEventEnds(currentTick)
```


**Parameters:**
- `currentTick` (ULONGLONG): Current tick count

**Returns:** None

**Description:** Checks and triggers event ends based on current time.

**Usage:**
```lua
Scheduler.CheckEventEnds(Timer.GetTick())
```

---

### Scheduler.GetEventName

```lua
Scheduler.GetEventName(iEventId)
```


**Parameters:**
- `iEventId` (int): Event ID

**Returns:** `string` - Event name

**Description:** Returns event name by event ID.

**Usage:**
```lua
local eventName = Scheduler.GetEventName(1)
Log.Add(string.format("Event: %s", eventName))
```

---

### Scheduler.HasSecondPrecisionEvents

```lua
Scheduler.HasSecondPrecisionEvents()
```


**Returns:** `bool` - `true` if any events use second precision, `false` otherwise

**Description:** Returns whether any loaded events use second-precision timing.

**Usage:**
```lua
if Scheduler.HasSecondPrecisionEvents() then
    Log.Add("Scheduler requires second-precision checks")
end
```

---

## Utility Namespace

Utility and helper functions.

### Utility.GetRandomRangedInt

```lua
Utility.GetRandomRangedInt(min, max)
```


**Parameters:**
- `min` (int): Minimum value (inclusive)
- `max` (int): Maximum value (inclusive)

**Returns:** `int` - Random value between min and max (inclusive)

**Description:** Returns random integer value between min and max (inclusive).

**Usage:**
```lua
local randomNum = Utility.GetRandomRangedInt(0, 100)  -- 0-100
Log.Add(string.format("Random: %d", randomNum))

-- Random item level
local itemLevel = Utility.GetRandomRangedInt(0, 15)  -- 0-15
```

---

### Utility.GetLargeRand

```lua
Utility.GetLargeRand()
```


**Returns:** `int` - Large random number

**Description:** Returns large random number.

**Usage:**
```lua
local largeRand = Utility.GetLargeRand()
```

---

### Utility.FireCracker

```lua
Utility.FireCracker(iPlayerIndex)
```


**Parameters:**
- `iPlayerIndex` (int): Player object index

**Returns:** None

**Description:** Generates firecracker visual effect for specified player.

**Usage:**
```lua
Utility.FireCracker(iPlayerIndex)
```

---

### Utility.SendEventTimer
```lua
Utility.SendEventTimer(playerIndex, milliseconds, countUp, displayType, deleteTimer)
```

> ⚠️ **Not available in s6** - This function does not exist in the s6 build.

**Parameters:**
- `playerIndex` (int): Player object index
- `milliseconds` (int): Timer duration in milliseconds (1000 = 1 second)
- `countUp` (int): Count direction - `0` = count down, `1` = count up
- `displayType` (int): Text label type (see table below)
- `deleteTimer` (int): Remove before expiry - `0` = show timer normally, `1` = remove immediately

**Display Types:**
| Value | Text Shown |
|-------|------------|
| `0` | No text |
| `1` | "Time limit" |
| `2` | "Remaining time" |
| `3` | "Hunting time" |
| `5` | "Survival time" |

**Returns:** None

**Description:** Sends a visual countdown or countup timer directly to a specific player's screen. The timer automatically disappears when it reaches zero. Use `deleteTimer = 1` only when you need to remove the timer before it naturally expires.

**Usage:**
```lua
-- Show 60-second countdown with "Remaining time" text
Utility.SendEventTimer(oPlayer.Index, 60000, 0, 2, 0)
-- Player sees: "Remaining time: 01:00" counting down
-- Automatically disappears after 60 seconds

-- Show 30-second countup with "Hunting time" text
Utility.SendEventTimer(oPlayer.Index, 30000, 1, 3, 0)
-- Player sees: "Hunting time: 00:00" counting up to 00:30
-- Automatically disappears after 30 seconds

-- Cancel/remove the timer before it expires
-- IMPORTANT: displayType must match the timer you're removing!
Utility.SendEventTimer(oPlayer.Index, 0, 0, 2, 1)
-- Must use same displayType (2) as when created
```

**Examples:**
```lua
-- Show buff duration (auto-removes when done)
function ShowBuffTimer(oPlayer, durationSeconds)
    local ms = durationSeconds * 1000
    Utility.SendEventTimer(oPlayer.Index, ms, 0, 2, 0)
    -- Timer automatically disappears after durationSeconds
end

-- Cancel buff timer early
function CancelBuffTimer(oPlayer)
    -- Must use same displayType (2) as in ShowBuffTimer!
    Utility.SendEventTimer(oPlayer.Index, 0, 0, 2, 1)
    -- Removes timer immediately before it expires
end

-- Event registration with cancel
local eventTimerType = 3  -- Store type for later removal

function ShowRegistrationTimer(oPlayer, durationSeconds)
    local ms = durationSeconds * 1000
    Utility.SendEventTimer(oPlayer.Index, ms, 1, eventTimerType, 0)
end

function CancelRegistration(oPlayer)
    -- Use same type as ShowRegistrationTimer
    Utility.SendEventTimer(oPlayer.Index, 0, 0, eventTimerType, 1)
end
```

**Important Notes:**
- This is a **visual-only** timer - no callback fires when it expires
- Timer **automatically disappears** when countdown/countup finishes
- The timer counts automatically on client side
- **CRITICAL:** When removing early (`deleteTimer = 1`), you **must** use the same `displayType` as when you created the timer
- To update the timer, send a new one with same type (replaces previous one)

**Common Mistake:**
```lua
-- ❌ WRONG - displayType doesn't match!
Utility.SendEventTimer(oPlayer.Index, 60000, 0, 2, 0)  -- Created with type 2
Utility.SendEventTimer(oPlayer.Index, 0, 0, 1, 1)      -- Trying to remove with type 1 (won't work!)

-- ✅ CORRECT - displayType matches
Utility.SendEventTimer(oPlayer.Index, 60000, 0, 2, 0)  -- Created with type 2
Utility.SendEventTimer(oPlayer.Index, 0, 0, 2, 1)      -- Removing with type 2 (works!)
```

**Difference from Timer.Create:**

| Feature | Timer.Create | Utility.SendEventTimer |
|---------|--------------|------------------------|
| Visual display | ✓ Yes | ✓ Yes |
| Callback when expires | ✓ Yes | ✗ No |
| Auto-cleanup on expiry | ✓ Yes | ✓ Yes |
| Named timers | ✓ Yes | ✗ No |
| Multiple players at once | ✓ Yes | ✗ One at a time |
| Control functions | ✓ Yes (Start/Stop/Remove) | ✗ Manual only |
| Removal | By name | By matching type |

**When to use:**
- Use **Timer.Create** when you need to execute code when time expires
- Use **Utility.SendEventTimer** for pure visual indicators where you handle logic separately

---

## Log Namespace

Server logging functions.

### Log.Add

```lua
Log.Add(szLog)
```


**Parameters:**
- `szLog` (string): Log message

**Returns:** None

**Description:** Adds log message to game server console with default color (white).

**Usage:**
```lua
Log.Add("Server started successfully")
Log.Add(string.format("Player %s connected", playerName))
```

---

### Log.AddC

```lua
Log.AddC(dwLogColor, szLog)
```


**Parameters:**
- `dwLogColor` (DWORD): Log color (use `Enums.LogColor` or `Helpers.RGB()`)
- `szLog` (string): Log message

**Returns:** None

**Description:** Adds colored log message to game server console.

**Usage:**
```lua
-- Using predefined colors
Log.AddC(Enums.LogColor.Red, "Critical error!")
Log.AddC(Enums.LogColor.Green, "Event started")
Log.AddC(Enums.LogColor.Yellow, "Warning: Low memory")

-- Using custom RGB color
Log.AddC(Helpers.RGB(255, 0, 255), "Custom magenta message")
```

---

## Lang Namespace

Language text retrieval functions.

### Lang.GetText

```lua
Lang.GetText(iLangID, iTextType, iTextID)
```

**Parameters:**
- `iLangID` (int): Language code (use `oPlayer.LangCode` to get the player's language)
- `iTextType` (int): Text category (use `Enums.eLANGUAGE_TEXT_TYPE`)
- `iTextID` (int): Text entry ID within the category

**Returns:** `string` - Localised text string

**Description:** Returns a localised text string from the language database for the given language, category, and text ID.

**Usage:**
```lua
-- Send localised message to player
local text = Lang.GetText(oPlayer.LangCode, Enums.eLANGUAGE_TEXT_TYPE.COMMON, 1)
Message.Send(0, oPlayer.Index, 0, text)
```

---

## UI Namespace

Server side of the Lua UI window channel. Listed here for completeness - the
window system, its wire format and the scripts around it get their own page.

### UI.SendWindowUse

```lua
UI.SendWindowUse(iPlayerIndex, iWindowId, iParam, iResult, szData)
```

**Parameters:**
- `iPlayerIndex` (int): Player object index
- `iWindowId` (int): Window id
- `iParam` (int): Action the answer belongs to
- `iResult` (int): Result code, `0` for success
- `szData` (string, optional): Payload bytes

**Returns:** None

**Description:** Raw send on the window channel. Scripts normally use
`UIWindow.Send`, which takes a player object and a payload writer and calls this
underneath.

---

## Net Namespace

Server side of the general (non-window) Lua channel, addressed by an opcode.

### Net.SendPacket

```lua
Net.SendPacket(iPlayerIndex, iOpcode, szData)
```

**Parameters:**
- `iPlayerIndex` (int): Player object index
- `iOpcode` (int): Opcode the client registered a handler for
- `szData` (string, optional): Payload bytes

**Returns:** None

**Description:** Raw send on the general channel; arrives at the client as
`Net.OnPacket(opcode, ...)`. Scripts normally use `Net.Send`, which takes a player
object and a payload writer and calls this underneath.

---

## Script Loading

Global functions for loading Lua scripts into the server scripting engine. These are called without a namespace prefix, typically from `Main.lua` during initialization.

### LoadScript

```lua
LoadScript(path)
```

**Parameters:**
- `path` (string): Relative path to the Lua script file (`.lua`)

**Returns:** None

**Description:** Loads and executes a Lua script file. The path is resolved automatically relative to the server's configured scripts directory.

**Usage:**
```lua
-- In Main.lua
LoadScript("Callbacks.lua")
LoadScript("EventHandler.lua")
LoadScript("Includes/EventScheduler.lua")
```

---

### LoadEncryptedScript

```lua
LoadEncryptedScript(path)
```

**Parameters:**
- `path` (string): Relative path to the encrypted Lua script file (`.lsc`)

**Returns:** None

**Description:** Loads and executes an encrypted Lua script file (`.lsc` format). Can be used as a drop-in replacement for `LoadScript` when the script file has been encrypted with the [IGC File Encrypt](https://www.igcn.mu/files/file/157-igc-file-encrypt/) tool. The path is resolved automatically relative to the server's configured scripts directory.

**Notes:**
- Files must be encrypted with the IGC File Encrypt tool before use
- Use `.lsc` extension for encrypted files to distinguish them from plain `.lua` files
- Functionally identical to `LoadScript` - only the file format differs

**Usage:**
```lua
-- Plain script
LoadScript("Callbacks.lua")

-- Encrypted equivalent (after encrypting Callbacks.lua → Callbacks.lsc)
LoadEncryptedScript("Callbacks.lsc")

-- Mix of plain and encrypted scripts
LoadScript("Includes/EventScheduler.lua")
LoadEncryptedScript("EventHandler.lsc")
```

---

## See Also

- [CALLBACKS](Callbacks) - Event callback reference
- [Player-Structure](Player-Structure) - Player object structure
- [Item-Structures](Item-Structures) - Item structures
- [Database-Structures](Database-Structures) - Database query structures
- `Defines/GlobalFunctions.lua` - Type hints for IDE
