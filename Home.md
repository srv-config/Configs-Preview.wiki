# Lua Scripting Reference

Complete documentation for MU Online server Lua scripting system.

---

## ⚠️ Documentation Notice

**This documentation and examples are under active development.** While we strive for accuracy, some examples or documentation may contain errors. These will be fixed on a regular basis as they are reported.

If you encounter any issues or inaccuracies:
- Double-check against the actual API behavior
- Report issues to the development team
- Check for updates regularly

---

## Which revision applies to your files

The documentation pages change over time, and the Lua files you were shipped were
written against one point in that history. Each page carries its own revision, and the
version list, `Lua-Versions`, maps every shipped Lua file to the minimum doc
revision that describes it.

Before you follow a page against a file you have, check that file in the version
list and read the page at the revision it names. A page newer than your file may
describe behaviour your version does not have yet.

---

## Which Lua am I writing?

Two runtimes, and they are not the same language version:

| Where | Runtime | Notable |
|-------|---------|---------|
| GameServer (`Data\Plugins\LuaAPI`) | **Lua 5.3** | real 64-bit integers, bitwise operators, `string.pack` |
| Game client ([Lua UI](LuaUI-Home) scripts) | **LuaJIT (Lua 5.1)** | every number is a double, no bitwise operators, no `string.pack` |

Everything on this page and in the function reference is the **server** side. If
you are writing a window script for the client, keep the 5.1 rules in mind and do
not copy helper code between the two halves unchanged.

---

## What you need purchased

| To use | Plugin |
|--------|--------|
| everything on this page - callbacks, the function reference, server scripts | **LuaAPI** |
| [Lua UI](LuaUI-Home) - client windows and controls | **LuaUI Ext**, on top of LuaAPI |
| [Custom Maps & Monsters](CustomGame-Home) - new worlds, own models, map and monster scripts | **Custom Map / Monster / NPC** |

**LuaUI Ext does not run on its own.** It extends LuaAPI rather than replacing it,
so LuaUI Ext without LuaAPI leaves you with no Lua at all.

The reverse is fine: LuaAPI alone gives you the whole server side, and window
scripts simply never load.

---

## Quick Start

**Learn the language.** The server runs Lua 5.3 - the
[Programming in Lua](https://www.lua.org/pil/1.html) book covers it. Client window
scripts run [LuaJIT (Lua 5.1)](https://luajit.org/); its
[extensions page](https://luajit.org/extensions.html) lists what differs, and
[Which Lua am I writing?](#which-lua-am-i-writing) above spells out the traps.

**Find what you need.** Each namespace and structure has its own page:

| I want to | Go to |
|-----------|-------|
| call a server function (Player, Item, Inventory, Coin, Combat, ...) | [Global Functions](Global-Functions) |
| read or change a player - stats, currency, VIP, cooldowns | [Player Structure](Player-Structure) |
| create, find, template or edit an item | [Item Structures](Item-Structures) |
| run code when the game does something (login, kill, level up, use item, command) | [Callbacks](Callbacks) |
| read or write the game database | [Database Structures](Database-Structures) |
| inspect a monster, or track spawns and deaths | [Monster Structure](Monster-Structure), [Monster Tracker](Event-MonsterTracker) |
| run something on a delay or a fixed schedule | [Timers](Timers), [Scheduler](Scheduler) |
| build an in-game window, client and server | [Lua UI](LuaUI-Home) |
| add a world the client never shipped with | [Adding a map](CustomMaps-Adding) |
| put your own model on a monster | [Adding a monster](CustomMonsters-Adding) |
| fade the horizon instead of ending in black | [Distance fog](CustomGame-Fog) |
| balance the classes - damage, defense, skills, PvP and PvM | [Character balance](Balance-Characters) |

**See it working.** [Common Tasks](#common-tasks) below has copy-paste snippets;
[Learning Path](#learning-path) is a longer guided route.

---

## Documentation Structure

### Structures

Game Server objects exposed to Lua - these cannot be instantiated, only accessed through functions:

- **[Player Object](Player-Structure)** - Main player/character object (stObject)
  - Player fields (Index, Level, Life, Mana, etc.)
  - userData substructure (Stats, Currency, VIP, Resets)
  - ActionTickCount timers (Cooldown system)
  - Methods: `GetInventoryItem()`, `GetWarehouseItem()`

- **[Item Structures](Item-Structures)** - Item system structures
  - ItemAttr (Read-only template from ItemList.txt)
  - CreateItemInfo (Create new items)
  - ItemInfo (Actual item instances)
  - BagItem (Item bag drop templates)

- **[Database Query Structures](Database-Structures)** - Database query results
  - QueryResultDS (DataServer query results)
  - QueryResultJS (JoinServer query results)
  - Callback handlers for query responses

### Functions

- **[Global Functions](Global-Functions)** - Complete API reference
  - 165+ functions organized in 28 namespaces
  - Server, Player, Item, Inventory, Combat, etc.

- **[Callbacks](Callbacks)** - Event callbacks
  - GameServer events (Initialize, Destroy, Join, Leave)
  - Player events (Login, Logout, LevelUp, Die, Respawn)
  - Item events (Use, Drop, Get, Equip, Repair)
  - Combat events (Attack, Kill, Die)
  - Database events (Query results)
  - Map & movement events
  - Shop & trading events

### Custom Maps & Monsters

Worlds above the original map range, monsters drawn from your own models, and a
sandboxed Lua state of their own for both.

- **[Custom Maps & Monsters](CustomGame-Home)** - what the system is, and how to switch it on
- **[Adding a map](CustomMaps-Adding)** - world files, registration, music
- **[Map scripts](CustomMaps-Scripts)** - handlers, order of execution, the Map API
- **[Object effects and animations](CustomMaps-ObjectTables)** - the per-world tables inside `Lang.mpr`
- **[Fading roofs](CustomMaps-Roofs)** - opening roofs over the player, from a table or a script
- **[Distance fog](CustomGame-Fog)** - fog per map, and the sky behind the terrain
- **[Adding a monster](CustomMonsters-Adding)** - config, models, sounds, glow
- **[Monster scripts](CustomMonsters-Scripts)** - handlers, render passes, attacks
- **[Monster skills](CustomMonsters-Skills)** - player skills on monsters, what the client draws and what a script adds
- **[Render flags](CustomMonsters-RenderFlags)** - the mask the body is drawn with
- **[Objects and the sandbox](CustomGame-Objects)** - the object API both kinds share
- **[Encrypting files](CustomGame-Encrypt)** - configs, scripts and terrain packed for a live client

---

### Character balance

Which of `CalcCharacter.ini`, `CalcCharacter.lua`, `FormulaData.xml`, the skill scripts and
`CalcMonster.ini` decides what, and the order to change them in.

- **[Character balance](Balance-Characters)** - the files, how a hit is put together, the order of changes

---

### Lua UI

Custom in-game windows, written in Lua on both the client and the GameServer.

- **[Lua UI](LuaUI-Home)** - what the system is, and how to switch it on
- **[File map](LuaUI-Files)** - what each script is for, and how each side loads them
- **[Creating windows](LuaUI-Windows)** - defining, sizing and placing a window
- **[Client and server](LuaUI-Server)** - a worked example across both halves
- **[Designing a window](LuaUI-Design)** - drawing, frame skins, button artwork
- **[Protocol](LuaUI-Protocol)** - actions, result codes, payload types
- **[Scrolling and scrollbars](LuaUI-Scrolling)** - panels, lists, bar styling
- **[Controls](LuaUI-Controls)** - labels, buttons, images, panels
- **[Text input](LuaUI-TextInput)** - length rules, character filters, IME, encoding
- **[Bitmap Slicer](LuaUI-BitmapSlicer)** - the tool that reads slice coordinates off an atlas for you

### Code Organization

- **`Defines/Constants.lua`** - Game constants
  - Inventory sizes, equipment slots
  - Map numbers, gate numbers
  - System limits and boundaries

- **`Defines/Enums.lua`** - Enumeration values
  - Character classes, VIP modes
  - Item categories, resistance types
  - Event types, message types

- **`Defines/Helpers.lua`** - Helper functions
  - `RGB(r, g, b)` - Create DWORD color value (Windows API compatible)
  - `MakeItemId(type, index)` - Create item ID from type and index
  - `GetItemType(id)` - Extract item type from item ID
  - `GetItemIndex(id)` - Extract item index from item ID

- **`Defines/Structs.lua`** - LuaDoc type hints for structures
  - IDE autocomplete support (optional)
  - Type annotations for Player, Item, Database structures
  - Not loaded at runtime

- **`Defines/GlobalFunctions.lua`** - LuaDoc type hints for functions
  - IDE autocomplete support (optional)
  - Type annotations for all server functions
  - Not loaded at runtime

---

## Common Tasks

### Working with Players

```lua
-- Get player object
local oPlayer = Player.GetObjByIndex(iPlayerIndex)
if oPlayer ~= nil then
    -- Access player data
    Log.Add(string.format("Player: Level %d, HP: %.0f", oPlayer.Level, oPlayer.Life))
    
    -- Access user data
    local money = oPlayer.userData.Money
    local resets = oPlayer.userData.Resets
end
```

**See:** [Player-Structure](Player-Structure)

### Working with Items

```lua
-- Working with Item IDs
local itemId = Helpers.MakeItemId(14, 13)  -- Creates 7181 (Jewel of Bless)
local itemType = Helpers.GetItemType(itemId)  -- Returns 14
local itemIndex = Helpers.GetItemIndex(itemId)  -- Returns 13

Log.Add(string.format("ItemID: %d, Type: %d, Index: %d", itemId, itemType, itemIndex))

-- Get item template
local itemAttr = Item.GetAttr(itemId)
if itemAttr ~= nil then
	local itemName = itemAttr:GetName()
	Log.Add("Item: " .. itemName)
end

-- Create new item
local itemInfo = CreateItemInfo.new()
itemInfo.ItemId = Helpers.MakeItemId(0, 0)  -- Kris (Sword)
itemInfo.ItemLevel = 9
itemInfo.Durability = 255
Item.Create(iPlayerIndex, itemInfo)

-- Check item type from inventory
local invItem = oPlayer:GetInventoryItem(12)  -- Inventory slot 12
if invItem ~= nil then
	local type = Helpers.GetItemType(invItem.ItemId)
	local index = Helpers.GetItemIndex(invItem.ItemId)
	Log.Add(string.format("Inventory slot 12: Type=%d, Index=%d", type, index))
end
```

**See:** [Item-Structures](Item-Structures)

### Cooldown System

```lua
-- Check cooldown
local oPlayer = Player.GetObjByIndex(iPlayerIndex)
local lastTick = oPlayer.ActionTickCount[1].tick

if (Timer.GetTick() - lastTick) >= 30000 then
    -- 30 seconds passed
    ActionTick.Set(iPlayerIndex, 0, Timer.GetTick(), "Teleport")
    -- Do action
else
    Message.Send(0, iPlayerIndex, 0, "Cooldown active")
end
```

**See:** ActionTickCount Structure section in [Player-Structure](Player-Structure)

### Database Queries

```lua
-- Your SQL, the value goes as an argument to ?
DB.QueryDS(iPlayerIndex, 1, "SELECT Name, cLevel, Money FROM Character WHERE Name = ?", playerName)
-- or a stored procedure, the value goes as its parameter (Custom_GetCharacter: see DB.CallDS in Global-Functions)
DB.CallDS(iPlayerIndex, 1, "Custom_GetCharacter", playerName)

-- Handle result - IMPORTANT: All values are returned as strings!
function onDSDBQueryReceive(iPlayerIndex, iQueryNumber, bIsLastPacket, iCurrentRow, iColumnCount, iCurrentPacket, oRow)
	if iQueryNumber == 1 and oRow ~= nil then
		local columnName = oRow:GetColumnName()
		local valueStr = oRow:GetValue()  -- Always returns string!
		
		-- Convert numeric columns to proper types
		if columnName == "cLevel" or columnName == "Money" then
			local numValue = math.tointeger(valueStr)  -- Convert to integer
			Log.Add(string.format("%s = %d", columnName, numValue))
		else
			Log.Add(string.format("%s = %s", columnName, valueStr))  -- String
		end
		
		if bIsLastPacket == 1 then
			Log.Add("Query complete")
		end
	end
end
```

**See:** [Database-Structures](Database-Structures) for type conversion details

### Iterating Objects (High Performance)

```lua
-- Iterate ALL objects (players, monsters, items)
Object.ForEach(function(oObject)
    if oObject.Type == Enums.ObjectType.MONSTER then
        Log.Add(string.format("Monster class %d", oObject.Class))
    end
    return true
end)

-- Iterate all players (10-20x faster than Lua loops)
Object.ForEachPlayer(function(oPlayer)
    if oPlayer.Level >= 400 then
        Message.Send(0, oPlayer.Index, 1, "High level bonus!")
    end
    return true  -- continue (return false to break)
end)

-- Iterate players on specific map
Object.ForEachPlayerOnMap(0, function(oPlayer)  -- Lorencia
    Player.SetMoney(oPlayer.Index, 1000000, false)
    return true
end)

-- Iterate monsters on map
Object.ForEachMonsterOnMap(2, function(oMonster)  -- Devias
    oMonster.AddLife = oMonster.AddLife + 5000
    return true
end)

-- Find specific monster type
Object.ForEachMonsterByClass(275, function(oMonster)  -- Golden Goblin
    Log.Add(string.format("Found at map %d", oMonster.MapNumber))
    return false  -- break after first find
end)

-- Party operations
Object.ForEachPartyMember(partyNumber, function(oMember)
    Message.Send(0, oMember.Index, 0, "Party quest complete!")
    return true
end)

-- Guild operations
Object.ForEachGuildMember("TopGuild", function(oMember)
    Player.SetMoney(oMember.Index, 5000000, false)
    return true
end)

-- AOE effects
Object.ForEachNearby(playerIndex, 10, function(oObject, distance)
    if oObject.Type == Enums.ObjectType.USER then
        Buff.Add(oObject, buffIndex, 0, 100, 0, 0, 60, 0, playerIndex)
    end
    return true
end)

-- Utility functions with optional filters
local playerCount = Object.CountPlayersOnMap(0)  -- All players
local elitePlayers = Object.CountPlayersOnMap(0, function(oPlayer)
    return oPlayer.Level >= 400  -- Only high level
end)
local monsterCount = Object.CountMonstersOnMap(2)  -- All monsters
local bossCount = Object.CountMonstersOnMap(2, function(oMonster)
    return oMonster.Class >= 200  -- Only bosses
end)
local oTarget = Object.GetObjByName("PlayerName")  -- Fast find
```

**See:** Object Namespace section in [Global-Functions](Global-Functions)

---

## API Organization

Functions are organized in namespaces for clarity:

| Namespace | Functions | Description |
|-----------|-----------|-------------|
| `Server` | 6 | Server info (code, name, VIP levels) |
| `Object` | 22 | Object limits, high-performance iterators, and utilities |
| `Player` | 23 | Player operations (get, recalc, reset, Skin Shop look) |
| `CashShop` | 1 | Cash Shop purchases |
| `Coin` | 6 | Zen, WCoin, Goblin Point and Ruud behind one set of calls |
| `Combat` | 1 | Combat information |
| `Stats` | 3 | Character stats management |
| `Inventory` | 10 | Inventory operations |
| `Item` | 16 | Item creation and attributes |
| `Monster` | 1 | Monster attributes |
| `NPC` | 2 | NPC talk answers and dialogs |
| `ItemBag` | 3 | Item bag system |
| `Buff` | 5 | Buff management |
| `Skill` | 2 | Skill usage |
| `Viewport` | 2 | Viewport creation/destruction |
| `Move` | 3 | Teleportation and movement |
| `Party` | 2 | Party information |
| `DB` | 4 | Database queries |
| `Message` | 1 | Send messages to players |
| `Timer` | 20 | Repeating and one-shot timers, see [Timers](Timers) |
| `ActionTick` | 4 | Cooldown timer management |
| `Scheduler` | 11 | Event scheduler system |
| `Utility` | 4 | Random numbers, effects |
| `Log` | 2 | Server logging |
| `Lang` | 1 | Localised text from the server language files |
| `UI` | 1 | Raw send on the Lua UI window channel |
| `Net` | 1 | Raw send on the general Lua channel |
| `EventMonsterTracker` | 16 | Event spawns and their bookkeeping, see [Event Monster Tracker](Event-MonsterTracker) |

**See:** [Global-Functions](Global-Functions)

---

## File Structure

```
Data\Plugins\LuaAPI\
├── Main.lua                   entry point - loads everything below  [LuaAPI]
├── Callbacks.lua              game event handlers                   [LuaAPI]
├── CallbacksDB.lua            database query results                [LuaAPI]
├── CallbacksUI.lua            window entry points                   [LuaUI Ext]
├── EventHandler.lua           custom event handlers                 [LuaAPI]
├── Timers.lua                 timer callbacks                       [LuaAPI]
├── Config/
│   └── EventScheduler.xml     scheduled event definitions           [LuaAPI]
├── Defines/
│   ├── Helpers.lua            helper functions                      [LuaAPI]
│   ├── Constants.lua          game constants                        [LuaAPI]
│   ├── Enums.lua              enumerations                          [LuaAPI]
│   ├── Structs.lua            type hints for structures (optional)  [LuaAPI]
│   ├── GlobalFunctions.lua    type hints for functions (optional)   [LuaAPI]
│   └── UIProtocol.lua         window ids, actions, result codes     [LuaUI Ext]
├── Includes/
│   ├── EventScheduler.lua     event scheduler system                [LuaAPI]
│   ├── TimerHelpers.lua       timer helpers                         [LuaAPI]
│   ├── SimpleXml.lua          small XML reader                      [LuaAPI]
│   ├── UIPacket.lua           payload reader and writer             [LuaUI Ext]
│   ├── UIWindow.lua           window registry and router            [LuaUI Ext]
│   └── Net.lua                general, non-window channel           [LuaUI Ext]
└── Windows/                   one file per window                   [LuaUI Ext]
```

Both plugins put their scripts in the same folder and share the same
subdirectories, so the tag on each line is what tells them apart - there is no
`LuaUI Ext\` directory to look in. Load order matters and is fixed in `Main.lua`:
a window script goes in last, after the includes it uses.

---

## Best Practices

### 1. Always Check for nil

```lua
local oPlayer = Player.GetObjByIndex(iPlayerIndex)
if oPlayer ~= nil then
    -- Safe to access player fields
end
```

### 2. Use Namespace Functions

```lua
-- ✅ Preferred (organized, clear)
Player.SetMoney(iPlayerIndex, 1000000)
Stats.Set(iPlayerIndex, Enums.StatType.STRENGTH, 1000)

```

### 3. Use Helper Functions

```lua
-- ✅ Correct
local itemId = Helpers.MakeItemId(0, 0)

-- ❌ Wrong
local itemId = 0 * 512 + 0  -- Error-prone
```

### 4. Understand Indexing

```lua
-- Player methods use 0-based indexing (C++ style)
local weapon = oPlayer:GetInventoryItem(0)

-- Array methods use 1-based indexing (Lua style)
local socket = itemInfo:GetSocket(1)

-- ActionTickCount array uses 1-based indexing
local tick = oPlayer.ActionTickCount[1].tick  -- First timer (C++ index 0)
```

### 5. Check Item Existence

```lua
local item = oPlayer:GetInventoryItem(slot)
if item ~= nil and item.IsItemExist then
    -- Safe to use item
end
```

---

## Learning Path

### Beginner

1. Read [Player-Structure](Player-Structure) to understand player objects
2. Check [Global-Functions](Global-Functions) for basic functions
3. Browse examples in structure documentation
4. Look at `Callbacks.lua` for event patterns

### Intermediate

1. Study [Item-Structures](Item-Structures) for item system
2. Learn database queries in [Callbacks](Callbacks)
3. Implement cooldown systems with ActionTickCount
4. Create custom event handlers

### Advanced

1. Build complex quest systems
2. Implement custom drop tables
3. Create scheduled events
4. Develop advanced combat mechanics

---

## Performance Tips

### Direct Field Access is Fast

```lua
-- ✅ Very fast - direct memory access
local hp = oPlayer.Life
local level = oPlayer.Level
```

### Cache Frequently Used Values

```lua
-- ✅ Good - cache for loops
local Player.IsConnected = Player.IsConnected
for i = 0, 100 do
    if Player.IsConnected(i) then
        -- Process player
    end
end

-- ❌ Slower - table lookup every iteration
for i = 0, 100 do
    if Player.IsConnected(i) then
        -- Process player
    end
end
```

### Minimize Function Calls in Tight Loops

```lua
-- ✅ Better - cache player object
local oPlayer = Player.GetObjByIndex(iPlayerIndex)
if oPlayer ~= nil then
    for i = 0, Constants.MAIN_INVENTORY_SIZE - 1 do
        local item = oPlayer:GetInventoryItem(i)
        if item ~= nil and item.IsItemExist then
            -- Process item using cached player object
            Log.Add(string.format("Slot %d: %s", i, item.Type))
        end
    end
end

-- ❌ Slower - repeated function calls
for i = 0, Constants.MAIN_INVENTORY_SIZE - 1 do
    local oPlayer = Player.GetObjByIndex(iPlayerIndex)  -- Called 120 times!
    if oPlayer ~= nil then
        local item = oPlayer:GetInventoryItem(i)
        -- Process item
    end
end
```

---

## Additional Resources

- **Documentation:** Complete API reference in this documentation
- **Support:** Contact development team for assistance
