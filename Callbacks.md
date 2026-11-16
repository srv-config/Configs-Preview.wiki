# Event Callbacks Reference

Complete reference for all event callback functions triggered by game server events.

---

## Table of Contents

- [Callback Types](#callback-types)
- [Where Callbacks Live](#where-callbacks-live)
- [Connection & Authentication](#connection--authentication)
- [Server Lifecycle](#server-lifecycle)
- [Warehouse Events](#warehouse-events)
- [Special Event Entries](#special-event-entries)
- [Player Progression](#player-progression)
- [Command Handling](#command-handling)
- [NPC Interaction](#npc-interaction)
- [Inventory Management](#inventory-management)
- [Inventory Insert](#inventory-insert)
- [Item Acquisition](#item-acquisition)
- [Equipment Events](#equipment-events)
- [Item Repair](#item-repair)
- [Map & Movement](#map--movement)
- [Combat & Death](#combat--death)
- [Shop & Trading](#shop--trading)
- [Cash Shop (X-Shop)](#cash-shop-x-shop)
- [Database Queries](#database-queries)

---

## Callback Types

**Sync (Synchronous):**
- Executed synchronously in C++ event flow
- Can return values to affect game logic
- Can prevent/allow actions
- Must complete quickly to avoid blocking

**Async (Asynchronous):**
- Executed asynchronously after event
- Cannot return values
- Cannot prevent actions
- Used for logging, notifications, custom logic

---

## Where Callbacks Live

The server loads `Main.lua` and nothing else by itself; every other script is
pulled in from there with `LoadScript`. Callbacks are spread over three files so
that one very long file does not have to carry everything:

| File | Holds |
|------|-------|
| `Callbacks.lua` | game events - everything on this page except the database section |
| `CallbacksDB.lua` | `onDSDBQueryReceive`, `onJSDBQueryReceive` |
| `CallbacksUI.lua` | the Lua UI entry points |

The split is for readability; the server does not care which file a callback comes
from. What it does care about is that each name is defined **once** - a second
definition of the same callback silently replaces the first, and the one that
loses is whichever loaded earlier.

That is also why your own code is better off in its own file, loaded from
`Main.lua`, than pasted into these: an update ships new versions of them.

---

## Connection & Authentication

### onCharacterSelectEnter

```lua
function onCharacterSelectEnter(oPlayer)
```

**Type:** Async

**Called when:** Player enters character selection screen

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `oPlayer` | object (stObject) | Player object entering character select |

**Usage:**
```lua
function onCharacterSelectEnter(oPlayer)
    if oPlayer ~= nil then
        Log.Add(string.format("Player entering character select: %s", oPlayer.Name))
    end
end
```

---

### onPlayerConnect

```lua
function onPlayerConnect(oPlayer)
```

**Type:** Async

**Called when:** Player successfully connects to game server

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `oPlayer` | object (stObject) | Player object that connected |

**Usage:**
```lua
function onPlayerConnect(oPlayer)
    if oPlayer ~= nil then
        Log.Add(string.format("Player connected: %s from IP: %s", oPlayer.Name, oPlayer.IP))
        Message.Send(0, oPlayer.Index, 1, "Welcome to the server!")
    end
end
```

---

### onPlayerLogin

```lua
function onPlayerLogin(oPlayer)
```

**Type:** Async

**Called when:** Player logs in with character

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `oPlayer` | object (stObject) | Player object that logged in |

**Usage:**
```lua
function onPlayerLogin(oPlayer)
    if oPlayer ~= nil then
        Log.Add(string.format("%s logged in - Level %d", oPlayer.Name, oPlayer.Level))
        
        -- Award daily login bonus
        if CheckDailyLogin(oPlayer.Index) then
            Player.SetMoney(oPlayer.Index, 100000, false)
            Message.Send(0, oPlayer.Index, 0, "Daily login bonus: 100,000 zen!")
        end
    end
end
```

---

### onPlayerDisconnect

```lua
function onPlayerDisconnect(oPlayer)
```

**Type:** Async

**Called when:** Player disconnects from server

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `oPlayer` | object (stObject) | Player object that disconnected |

**Usage:**
```lua
function onPlayerDisconnect(oPlayer)
    if oPlayer ~= nil then
        Log.Add(string.format("Player disconnected: %s", oPlayer.Name))
        
        -- Clean up player-specific data
        ClearPlayerTimers(oPlayer.Index)
        RemoveFromActiveEvents(oPlayer.Index)
    end
end
```

---

## Server Lifecycle

### onGameServerStart

```lua
function onGameServerStart()
```

**Type:** Async

**Called when:** Game server starts

**Parameters:** None

**Usage:**
```lua
function onGameServerStart()
    Log.Add("=== Game Server Started ===")
    Log.Add(string.format("Server: %s (Code: %d)", Server.GetName(), Server.GetCode()))
    Log.Add(string.format("Max Players: %d", Object.GetMaxOnlineUser()))
    
    -- Initialize server-wide systems
    InitializeEventScheduler()
    LoadItemBags()
    StartGlobalTimers()
end
```

---


### onDisconnectAllPlayers

```lua
function onDisconnectAllPlayers()
```

**Type:** Async

**Called when:** Server initiates forced shutdown (disconnects all players immediately)

**Parameters:** None

**Usage:**
```lua
function onDisconnectAllPlayers()
    Log.Add("[Server] Forced shutdown initiated - disconnecting all players")
    
    -- Save any pending data
    SaveServerState()
    
    -- Log shutdown event
    Database.LogEvent("SERVER_FORCED_SHUTDOWN", os.date("%Y-%m-%d %H:%M:%S"))
end
```

---

### onLogOutAllPlayers

```lua
function onLogOutAllPlayers()
```

**Type:** Async

**Called when:** Server initiates graceful shutdown (requests logout for all players)

**Parameters:** None

**Usage:**
```lua
function onLogOutAllPlayers()
    Log.Add("[Server] Graceful shutdown initiated - requesting all players to log out")
    
    -- Notify all players
    Message.Send(0, -1, 1, "Server maintenance in 5 minutes. Please log out safely.")
    
    -- Save all character data
    for player in Object.Iterator(Object.IteratorType.PLAYER) do
        if player ~= nil then
            Database.SaveCharacter(player.Index)
        end
    end
end
```

---

### onDisconnectAllPlayersWithReconnect

```lua
function onDisconnectAllPlayersWithReconnect()
```

> ⚠️ **Not available in s6** - This callback does not exist in the s6 build.

**Type:** Async

**Called when:** Server initiates restart (disconnects players with reconnect allowed)

**Parameters:** None

**Usage:**
```lua
function onDisconnectAllPlayersWithReconnect()
    Log.Add("[Server] Server restart initiated - players can reconnect")
    
    -- Notify players about restart
    Message.Send(0, -1, 1, "Server restarting now. You can reconnect in 2 minutes.")
    
    -- Log restart event with timestamp
    Database.LogEvent("SERVER_RESTART", os.date("%Y-%m-%d %H:%M:%S"))
    
    -- Save restart flag for post-restart processing
    Server.SetCustomValue("last_restart_time", os.time())
end
```

---

## Warehouse Events

### onOpenWarehouse

```lua
function onOpenWarehouse(oPlayer)
```

**Type:** Async

**Called when:** Player opens warehouse

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `oPlayer` | object (stObject) | Player opening warehouse |

**Usage:**
```lua
function onOpenWarehouse(oPlayer)
    if oPlayer ~= nil then
        Log.Add(string.format("%s opened warehouse", oPlayer.Name))
        
        -- Check for VIP benefits
        if oPlayer.userData.VipType > 0 then
            Message.Send(0, oPlayer.Index, 0, "VIP: Extended warehouse space active")
        end
    end
end
```

---

### onCloseWarehouse

```lua
function onCloseWarehouse(oPlayer)
```

**Type:** Async

**Called when:** Player closes warehouse

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `oPlayer` | object (stObject) | Player closing warehouse |

**Usage:**
```lua
function onCloseWarehouse(oPlayer)
    if oPlayer ~= nil then
        Log.Add(string.format("%s closed warehouse", oPlayer.Name))
    end
end
```

---

## Special Event Entries

### onBloodCastleEnter

```lua
function onBloodCastleEnter(oPlayer, EventLevel)
```

**Type:** Async

**Called when:** Player enters Blood Castle event

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `oPlayer` | object (stObject) | Player entering event |
| `EventLevel` | int | Blood Castle level (1-8) |

**Usage:**
```lua
function onBloodCastleEnter(oPlayer, EventLevel)
    if oPlayer ~= nil then
        Log.Add(string.format("%s entered Blood Castle Level %d", oPlayer.Name, EventLevel))
        Message.Send(0, oPlayer.Index, 1, string.format("Blood Castle %d - Good luck!", EventLevel))
    end
end
```

---

### onChaosCastleEnter

```lua
function onChaosCastleEnter(oPlayer, EventLevel)
```

**Type:** Async

**Called when:** Player enters Chaos Castle event

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `oPlayer` | object (stObject) | Player entering event |
| `EventLevel` | int | Chaos Castle level (1-7) |

**Usage:**
```lua
function onChaosCastleEnter(oPlayer, EventLevel)
    if oPlayer ~= nil then
        Log.Add(string.format("%s entered Chaos Castle Level %d", oPlayer.Name, EventLevel))
    end
end
```

---

### onDevilSquareEnter

```lua
function onDevilSquareEnter(oPlayer, EventLevel)
```

**Type:** Async

**Called when:** Player enters Devil Square event

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `oPlayer` | object (stObject) | Player entering event |
| `EventLevel` | int | Devil Square level (1-7) |

**Usage:**
```lua
function onDevilSquareEnter(oPlayer, EventLevel)
    if oPlayer ~= nil then
        Log.Add(string.format("%s entered Devil Square Level %d", oPlayer.Name, EventLevel))
    end
end
```

---

## Player Progression

### onPlayerLevelUp

```lua
function onPlayerLevelUp(oPlayer)
```

> ⚠️ **Not available in s6** - This callback does not exist in the s6 build.

**Type:** Async

**Called when:** Player gains a level

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `oPlayer` | object (stObject) | Player that leveled up |

**Usage:**
```lua
function onPlayerLevelUp(oPlayer)
    if oPlayer ~= nil then
        Log.Add(string.format("%s reached level %d", oPlayer.Name, oPlayer.Level))
        
        -- Award level milestone rewards
        if oPlayer.Level == 400 then
            Message.Send(0, -1, 1, string.format("%s reached level 400!", oPlayer.Name))
            Player.SetMoney(oPlayer.Index, 10000000, false)
        end
    end
end
```

---

### onPlayerMasterLevelUp

```lua
function onPlayerMasterLevelUp(oPlayer)
```

**Type:** Async

**Called when:** Player gains a master level

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `oPlayer` | object (stObject) | Player that gained master level |

**Usage:**
```lua
function onPlayerMasterLevelUp(oPlayer)
    if oPlayer ~= nil then
        local mlevel = oPlayer.userData.MasterLevel
        Log.Add(string.format("%s reached master level %d", oPlayer.Name, mlevel))
        
        if mlevel == 200 then
            Message.Send(0, -1, 1, string.format("%s achieved ML 200!", oPlayer.Name))
        end
    end
end
```

---


### onPlayerReset

```lua
function onPlayerReset(oPlayer)
```

> ⚠️ **Not available in s6** - This callback does not exist in the s6 build.

**Type:** Sync

**Called when:** Player performs character reset

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `oPlayer` | object (stObject) | Player performing reset |

**Usage:**
```lua
function onPlayerReset(oPlayer)
    if oPlayer ~= nil then
        local resets = oPlayer.userData.Resets + 1
        Log.Add(string.format("%s performed reset #%d", oPlayer.Name, resets))
        
        -- Award reset rewards
        Message.Send(0, oPlayer.Index, 1, string.format("Reset #%d complete!", resets))
    end
end
```

---

## Command Handling

### onUseCommand

```lua
function onUseCommand(oPlayer, szCmd)
```

**Type:** Sync (can prevent command execution)

**Called when:** Player types a command (any string starting with `/`)

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `oPlayer` | object (stObject) | Player who typed the command |
| `szCmd` | string | Full command string as typed, including the leading `/` (e.g. `"/post Hello World"`) |

**Return value:**

| Return | Effect |
|--------|--------|
| `1` | Block command - C++ stops processing it |
| `0` or `nil` | Allow command - C++ continues normal execution |

**Notes:**
- `szCmd` is the raw string. Split it into parts in Lua using `string.gmatch(szCmd, "%S+")`.
- The first part (`parts[1]`) is the command name including the `/` prefix.
- Remaining parts are arguments in order.

**Usage:**
```lua
function onUseCommand(oPlayer, szCmd)
	if oPlayer == nil then return 0 end

	-- Split into parts: "/post Hello World" -> {"/post", "Hello", "World"}
	local parts = {}
	for part in string.gmatch(szCmd, "%S+") do
		table.insert(parts, part)
	end

	local cmd = parts[1] or ""

	-- Example: custom /online command
	if cmd == "/online" then
		local count = 0
		Object.ForEachPlayer(function(oP)
			count = count + 1
			return true
		end)
		Message.Send(0, oPlayer.Index, 0, string.format("Players online: %d", count))
		return 1  -- block default handler

	-- Example: block non-GM players from using /move
	elseif cmd == "/move" then
		if oPlayer.GameMaster == 0 then
			Message.Send(0, oPlayer.Index, 0, "You don't have permission to use that command.")
			Log.Add(string.format("[CMD] %s tried to use %s", oPlayer.Name, szCmd))
			return 1  -- block
		end
	end

	return 0  -- allow all other commands
end
```

---

## NPC Interaction

### onNpcTalk

```lua
function onNpcTalk(oPlayer, oNpc)
```

**Type:** Sync

**Called when:** Player talks to NPC - an object of type NPC: the server's own NPC classes, `ShopList.xml` shop NPCs, and custom ids marked `IsNpc="1"` in `MonsterList.xml` (see [A talking NPC](CustomMonsters-Adding#a-talking-npc))

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `oPlayer` | object (stObject) | Player talking to NPC |
| `oNpc` | object (stObject) | NPC object (same structure as player/monster) |

**Return value:**

| Return | Effect |
|--------|--------|
| `1` | Skip the NPC's own handling - its dialog, shop, warehouse or chaos machine |
| `0` or `nil` | The NPC works as usual |

A bound [window from an NPC](LuaUI-Server#opening-a-window-from-an-npc) is answered
here first: `Callbacks.lua` returns `1` when `NpcWindow.OnTalk` takes the NPC.

**Usage:**
```lua
function onNpcTalk(oPlayer, oNpc)
    if oPlayer ~= nil and oNpc ~= nil then
        Log.Add(string.format("%s talked to NPC %d", oPlayer.Name, oNpc.Class))
        
        -- A greeting from one NPC
        if oNpc.Class == 257 then  -- Shadow Phantom Soldier
            Message.Send(0, oPlayer.Index, 0, "Welcome, traveller!")
        end
    end
    return 0
end
```

---

### onCloseWindow

```lua
function onCloseWindow(oPlayer)
```

**Type:** Sync

**Called when:** The client sends the game's close-window packet - closing an NPC dialog, shop or warehouse, or hiding a Lua window the server let open. The packet names no window

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `oPlayer` | object (stObject) | Player who closed the window |

**Return value:**

| Return | Effect |
|--------|--------|
| `1` | Skip the engine's close handling - the interface state, a Lua window's `LUAWINDOW` included, stays set |
| `0` or `nil` | The server ends the open interface (cancels a trade, closes a warehouse) and resets the state to `NONE`; the Cash Shop and a chaos box are left alone |

**Usage:**
```lua
function onCloseWindow(oPlayer)
    if oPlayer ~= nil then
        
    end
    return 0
end
```

---

## Inventory Management

### onItemUse

```lua
function onItemUse(iResult, oPlayer, oItem, iItemSourcePos, iItemTargetPos)
```

**Type:** Sync

**Called when:** Player uses right-clickable item

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `iResult` | int | Use result (-1 = error and inventory unlock, 1 = success and stop C++ code execution, 0 = success and continue C++ code execution) |
| `oPlayer` | object (stObject) | Player moving item |
| `oItem` | object (stItemInfo) | Item being clicked |
| `iItemSourcePos` | int | Source inventory slot |
| `iItemTargetPos` | int | Target inventory slot |

### onInventoryMoveItem

```lua
function onInventoryMoveItem(oPlayer, iItemSourcePos, iItemTargetPos, btResult)
```

**Type:** Async

**Called when:** Player moves item in main inventory

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `oPlayer` | object (stObject) | Player moving item |
| `iItemSourcePos` | int | Source inventory slot |
| `iItemTargetPos` | int | Target inventory slot |
| `btResult` | int | Move result (1 = success, 0 = failed) |

**Usage:**
```lua
function onInventoryMoveItem(oPlayer, iItemSourcePos, iItemTargetPos, btResult)
    if oPlayer ~= nil and btResult == 1 then
        Log.Add(string.format("%s moved item from slot %d to %d", 
            oPlayer.Name, iItemSourcePos, iItemTargetPos))
    end
end
```

---

### onEventInventoryMoveItem

```lua
function onEventInventoryMoveItem(oPlayer, iItemSourcePos, iItemTargetPos, btResult)
```

> ⚠️ **Not available in s6** - This callback does not exist in the s6 build.

**Type:** Async

**Called when:** Player moves item in event inventory

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `oPlayer` | object (stObject) | Player moving item |
| `iItemSourcePos` | int | Source event inventory slot |
| `iItemTargetPos` | int | Target event inventory slot |
| `btResult` | int | Move result (1 = success, 0 = failed) |

**Usage:**
```lua
function onEventInventoryMoveItem(oPlayer, iItemSourcePos, iItemTargetPos, btResult)
    if oPlayer ~= nil and btResult == 1 then
        Log.Add(string.format("%s moved event item %d -> %d", 
            oPlayer.Name, iItemSourcePos, iItemTargetPos))
    end
end
```

---

### onMuunInventoryMoveItem

```lua
function onMuunInventoryMoveItem(oPlayer, iItemSourcePos, iItemTargetPos, btResult)
```

> ⚠️ **Not available in s6** - This callback does not exist in the s6 build.

**Type:** Async

**Called when:** Player moves Muun item in inventory

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `oPlayer` | object (stObject) | Player moving Muun item |
| `iItemSourcePos` | int | Source Muun inventory slot |
| `iItemTargetPos` | int | Target Muun inventory slot |
| `btResult` | int | Move result (1 = success, 0 = failed) |

**Usage:**
```lua
function onMuunInventoryMoveItem(oPlayer, iItemSourcePos, iItemTargetPos, btResult)
    if oPlayer ~= nil and btResult == 1 then
        Log.Add(string.format("%s moved Muun item %d -> %d", 
            oPlayer.Name, iItemSourcePos, iItemTargetPos))
    end
end
```

---

## Inventory Insert

These fire whenever an item is placed into a slot of an inventory, from any source.
`iItemPos` is the destination slot, `sItemType` the item type.

### onInventoryInsertItem

```lua
function onInventoryInsertItem(oPlayer, iItemPos, sItemType)
```

**Type:** Async

**Called when:** An item is inserted into the main inventory

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `oPlayer` | object (stObject) | Player receiving the item |
| `iItemPos` | integer | Inventory slot the item was placed in |
| `sItemType` | short | Item type ID |

---

### onMuunInventoryInsertItem

```lua
function onMuunInventoryInsertItem(oPlayer, iItemPos, sItemType)
```

**Type:** Async

**Called when:** An item is inserted into the Muun inventory

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `oPlayer` | object (stObject) | Player receiving the Muun item |
| `iItemPos` | integer | Muun-inventory slot the item was placed in |
| `sItemType` | short | Item type ID |

---

### onEventInventoryInsertItem

```lua
function onEventInventoryInsertItem(oPlayer, iItemPos, sItemType)
```

**Type:** Async

**Called when:** An item is inserted into the event inventory

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `oPlayer` | object (stObject) | Player receiving the event item |
| `iItemPos` | integer | Event-inventory slot the item was placed in |
| `sItemType` | short | Item type ID |

---

## Item Acquisition

### onItemGet

```lua
function onItemGet(oPlayer, iItemPos, sItemType, sItemLevel, btItemDur, btItemElement)
```

**Type:** Async

**Called when:** Player picks up item from ground

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `oPlayer` | object (stObject) | Player picking up item |
| `iItemPos` | integer | Inventory slot the item landed in |
| `sItemType` | short | Item type ID |
| `sItemLevel` | short | Item level |
| `btItemDur` | BYTE | Item durability |
| `btItemElement` | BYTE | Item element type |

**Usage:**
```lua
function onItemGet(oPlayer, iItemPos, sItemType, sItemLevel, btItemDur, btItemElement)
    if oPlayer ~= nil then
        local itemAttr = Item.GetAttr(sItemType)
        if itemAttr ~= nil then
            local itemName = itemAttr:GetName()
            Log.Add(string.format("%s picked up: %s +%d", 
                oPlayer.Name, itemName, sItemLevel))
        end
    end
end
```

---

### onEventItemGet

```lua
function onEventItemGet(oPlayer, iItemPos, sItemType, sItemLevel, btItemDur, btItemElement)
```

> ⚠️ **Not available in s6** - This callback does not exist in the s6 build.

**Type:** Async

**Called when:** Player acquires event item

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `oPlayer` | object (stObject) | Player acquiring item |
| `iItemPos` | integer | Event-inventory slot the item landed in |
| `sItemType` | short | Item type ID |
| `sItemLevel` | short | Item level |
| `btItemDur` | BYTE | Item durability |
| `btItemElement` | BYTE | Item element type |

**Usage:**
```lua
function onEventItemGet(oPlayer, iItemPos, sItemType, sItemLevel, btItemDur, btItemElement)
    if oPlayer ~= nil then
        Log.Add(string.format("%s got event item: %d +%d", 
            oPlayer.Name, sItemType, sItemLevel))
    end
end
```

---

### onMuunItemGet

```lua
function onMuunItemGet(oPlayer, iItemPos, sItemType, sItemLevel, btItemDur, btItemElement)
```

> ⚠️ **Not available in s6** - This callback does not exist in the s6 build.

**Type:** Async

**Called when:** Player acquires Muun item

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `oPlayer` | object (stObject) | Player acquiring Muun |
| `iItemPos` | integer | Muun-inventory slot the item landed in |
| `sItemType` | short | Item type ID |
| `sItemLevel` | short | Item level |
| `btItemDur` | BYTE | Item durability |
| `btItemElement` | BYTE | Item element type |

**Usage:**
```lua
function onMuunItemGet(oPlayer, iItemPos, sItemType, sItemLevel, btItemDur, btItemElement)
    if oPlayer ~= nil then
        Log.Add(string.format("%s acquired Muun: %d +%d", 
            oPlayer.Name, sItemType, sItemLevel))
    end
end
```

---

## Equipment Events

### onItemEquip

```lua
function onItemEquip(oPlayer, iItemSourcePos, iItemTargetPos, btResult)
```

**Type:** Async

**Called when:** Player equips item

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `oPlayer` | object (stObject) | Player equipping item |
| `iItemSourcePos` | int | Source inventory slot |
| `iItemTargetPos` | int | Equipment slot |
| `btResult` | int | Equip result (1 = success, 0 = failed) |

**Usage:**
```lua
function onItemEquip(oPlayer, iItemSourcePos, iItemTargetPos, btResult)
    if oPlayer ~= nil and btResult == 1 then
        local item = oPlayer:GetInventoryItem(iItemTargetPos)
        if item ~= nil then
            Log.Add(string.format("%s equipped item in slot %d", 
                oPlayer.Name, iItemTargetPos))
            
            -- Recalculate stats after equipment change
            Player.ReCalc(oPlayer.Index)
        end
    end
end
```

---

### onItemUnEquip

```lua
function onItemUnEquip(oPlayer, iItemSourcePos, iItemTargetPos, btResult)
```

**Type:** Async

**Called when:** Player unequips item

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `oPlayer` | object (stObject) | Player unequipping item |
| `iItemSourcePos` | int | Equipment slot |
| `iItemTargetPos` | int | Target inventory slot |
| `btResult` | int | Unequip result (1 = success, 0 = failed) |

**Usage:**
```lua
function onItemUnEquip(oPlayer, iItemSourcePos, iItemTargetPos, btResult)
    if oPlayer ~= nil and btResult == 1 then
        Log.Add(string.format("%s unequipped item from slot %d", 
            oPlayer.Name, iItemSourcePos))
        
        -- Recalculate stats
        Player.ReCalc(oPlayer.Index)
    end
end
```

---

## Item Repair

### onItemRepair

```lua
function onItemRepair(oPlayer, oItem)
```

**Type:** Async

**Called when:** Player repairs item at NPC

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `oPlayer` | object (stObject) | Player repairing item |
| `oItem` | object (ItemInfo) | Item being repaired |

**Usage:**
```lua
function onItemRepair(oPlayer, oItem)
    if oPlayer ~= nil and oItem ~= nil then
        local itemAttr = Item.GetAttr(oItem.Type)
        if itemAttr ~= nil then
            local itemName = itemAttr:GetName()
            Log.Add(string.format("%s repaired: %s", oPlayer.Name, itemName))
        end
    end
end
```

---

## Map & Movement

### onCharacterJoinMap

```lua
function onCharacterJoinMap(oPlayer)
```

**Type:** Async

**Called when:** Player joins map after login or teleport

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `oPlayer` | object (stObject) | Player joining map |

**Usage:**
```lua
function onCharacterJoinMap(oPlayer)
    if oPlayer ~= nil then
        Log.Add(string.format("%s joined map %d at (%d, %d)", 
            oPlayer.Name, oPlayer.MapNumber, oPlayer.X, oPlayer.Y))
        
        -- Check for map-specific events
        if oPlayer.MapNumber == 10 then  -- Devias
            Message.Send(0, oPlayer.Index, 0, "Welcome to Devias!")
        end
    end
end
```

---

### onMoveMap

```lua
function onMoveMap(oPlayer, wMapNumber, btPosX, btPosY, iGateNumber)
```

**Type:** Async

**Called when:** Player moves between maps

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `oPlayer` | object (stObject) | Player moving |
| `wMapNumber` | WORD | Target map number |
| `btPosX` | BYTE | Target X coordinate |
| `btPosY` | BYTE | Target Y coordinate |
| `iGateNumber` | int | Gate number used (-1 if not gate) |

**Usage:**
```lua
function onMoveMap(oPlayer, wMapNumber, btPosX, btPosY, iGateNumber)
    if oPlayer ~= nil then
        Log.Add(string.format("%s moved to map %d (%d, %d) via gate %d", 
            oPlayer.Name, wMapNumber, btPosX, btPosY, iGateNumber))
    end
end
```

---

### onMapTeleport

```lua
function onMapTeleport(oPlayer, iGateNumber)
```

> ⚠️ **Not available in s6** - This callback does not exist in the s6 build. It fires when a gate teleport completes **without** a full map transition (same-map gate or instant warp). In s6 this code path has no Lua callback. Gate teleports **with** a full map change fire `onMoveMap` in both s6 and s7+.

**Type:** Async

**Called when:** Player uses map gate/portal

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `oPlayer` | object (stObject) | Player using gate |
| `iGateNumber` | int | Gate index |

**Usage:**
```lua
function onMapTeleport(oPlayer, iGateNumber)
    if oPlayer ~= nil then
        Log.Add(string.format("%s used gate %d", oPlayer.Name, iGateNumber))
        
        -- Check gate cooldown
        local lastGateTick = oPlayer.ActionTickCount[1].tick
        if (Timer.GetTick() - lastGateTick) < 5000 then
            Message.Send(0, oPlayer.Index, 0, "Gate cooldown: 5 seconds")
        else
            ActionTick.Set(oPlayer.Index, 1, Timer.GetTick(), "Gate")
        end
    end
end
```

---

### onTeleport

```lua
function onTeleport(oPlayer, wMapNumber, btPosX, btPosY)
```

**Type:** Async

**Called when:** Player uses teleport command or item

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `oPlayer` | object (stObject) | Player teleporting |
| `wMapNumber` | WORD | Target map number |
| `btPosX` | BYTE | Target X coordinate |
| `btPosY` | BYTE | Target Y coordinate |

**Usage:**
```lua
function onTeleport(oPlayer, wMapNumber, btPosX, btPosY)
    if oPlayer ~= nil then
        Log.Add(string.format("%s teleported to map %d (%d, %d)", 
            oPlayer.Name, wMapNumber, btPosX, btPosY))
    end
end
```

---

### onTeleportMagicUse

```lua
function onTeleportMagicUse(oPlayer, btPosX, btPosY)
```

**Type:** Async

**Called when:** Player uses teleport magic skill

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `oPlayer` | object (stObject) | Player using teleport skill |
| `btPosX` | BYTE | Target X coordinate |
| `btPosY` | BYTE | Target Y coordinate |

**Usage:**
```lua
function onTeleportMagicUse(oPlayer, btPosX, btPosY)
    if oPlayer ~= nil then
        Log.Add(string.format("%s teleported to (%d, %d) using magic", 
            oPlayer.Name, btPosX, btPosY))
    end
end
```

---

### onMapMoveRequest

```lua
function onMapMoveRequest(oPlayer, oWarp)
```

**Type:** Sync (can prevent the move)

**Called when:** Player asks to move to another map through a warp entry, before the server checks zen, level or VIP requirements

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `oPlayer` | object (stObject) | Player asking to move |
| `oWarp` | object (WarpData) | The warp entry asked for, or `nil` when the index is not in MoveReq.xml |

**WarpData fields:**

| Field | Type | Description |
|-------|------|-------------|
| `Index` | int | Warp index, as in MoveReq.xml |
| `NeedZen` | int | Zen the move costs |
| `NeedLevel` | int | Minimum level |
| `MaxLevel` | int | Maximum level |
| `NeedVipLevel` | int | Minimum VIP level |
| `GateNumber` | int | Gate the player lands on |
| `DifficultyOrder` | int | Order in the warp list by difficulty |
| `AlphabetOrder` | int | Order in the warp list by name |
| `MonsterClass` | int | Monster class shown beside the entry |
| `GetName()` | string | Warp name |
| `GetEngName()` | string | Warp name in English |

**Return value:**

| Return | Effect |
|--------|--------|
| `1` | Block the move - the server stops processing the request and sends nothing back |
| `0` or `nil` | Allow the move - the server continues with its own checks |

**Notes:**
- Blocking sends no message of its own. Tell the player why with `Message.Send` before returning `1`, or they see the warp simply do nothing.
- `oWarp` is nil for an index MoveReq.xml does not carry, which a crafted packet can ask for. Check it before reading a field.
- The fields are the entry as configured, not what the player can afford. The server checks zen, level and VIP after this callback.

**Usage:**
```lua
function onMapMoveRequest(oPlayer, oWarp)
    if oPlayer == nil or oWarp == nil then return 0 end

    -- Close the paid warps for the first hour of an event
    if oWarp.NeedZen > 0 and Event.GetRemainTime(1) > 0 then
        Message.Send(0, oPlayer.Index, 1, string.format("%s is closed during the event.", oWarp:GetName()))
        return 1
    end

    return 0
end
```

---

## Combat & Death

### onCheckUserTarget

```lua
function onCheckUserTarget(oPlayer, oTarget)
```

**Type:** Sync (can block targeting)

**Called when:** A player attempts to attack any target - another player (PvP) or a monster

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `oPlayer` | object (stObject) | Attacking player |
| `oTarget` | object (stObject) | Target (player or monster) |

**Return value:**

| Return | Effect |
|--------|--------|
| `1` (or any non-zero) | Block - attack/targeting is denied |
| `0` or `nil` | Allow - attack proceeds normally |

**Notes:**
- Fires **before** the attack is processed, allowing full prevention
- Fires for both **player vs. player** and **player vs. monster**
- `oTarget` may be `nil` if target index is `<= 0` - always nil-check before use
- Check `oTarget.Type` to distinguish between player (`Enums.ObjectType.USER`) and monster (`Enums.ObjectType.MONSTER`) targets

**Usage:**
```lua
function onCheckUserTarget(oPlayer, oTarget)
    if oPlayer == nil or oTarget == nil then return 0 end

    -- PvP only: block attacks on players below level 50
    if oTarget.Type == Enums.ObjectType.USER and oTarget.Level < 50 then
        Message.Send(0, oPlayer.Index, 0, "You cannot attack players below level 50.")
        return 1
    end

    -- Block friendly-fire within same guild
    if oTarget.Type == Enums.ObjectType.USER and oPlayer.GuildNumber > 0 and oPlayer.GuildNumber == oTarget.GuildNumber then
        Message.Send(0, oPlayer.Index, 0, "You cannot attack guild members.")
        return 1
    end

    return 0
end
```

---

### onPlayerKill

```lua
function onPlayerKill(oPlayer, oTarget)
```

**Type:** Async

**Called when:** Player kills another player

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `oPlayer` | object (stObject) | Player who killed |
| `oTarget` | object (stObject) | Player who was killed |

**Usage:**
```lua
function onPlayerKill(oPlayer, oTarget)
    if oPlayer ~= nil and oTarget ~= nil then
        Log.Add(string.format("%s killed %s", oPlayer.Name, oTarget.Name))
        
        -- Award PK points or penalties
        Message.Send(0, -1, 0, string.format("%s killed %s!", 
            oPlayer.Name, oTarget.Name))
    end
end
```

---

### onPlayerDie

```lua
function onPlayerDie(oPlayer, oTarget)
```

**Type:** Async

**Called when:** Player dies

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `oPlayer` | object (stObject) | Player who died |
| `oTarget` | Player/Monster | Object that killed player |

**Usage:**
```lua
function onPlayerDie(oPlayer, oTarget)
    if oPlayer ~= nil then
        if oTarget ~= nil then
            Log.Add(string.format("%s was killed by %s", 
                oPlayer.Name, oTarget.Name or "Monster"))
        else
            Log.Add(string.format("%s died", oPlayer.Name))
        end
        
        -- Clear player timers on death
        for i = 0, 2 do
            ActionTick.Clear(oPlayer.Index, i)
        end
    end
end
```

---

### onPlayerRespawn

```lua
function onPlayerRespawn(oPlayer)
```

**Type:** Async

**Called when:** Player respawns after death

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `oPlayer` | object (stObject) | Player respawning |

**Usage:**
```lua
function onPlayerRespawn(oPlayer)
    if oPlayer ~= nil then
        Log.Add(string.format("%s respawned at map %d", 
            oPlayer.Name, oPlayer.MapNumber))
        
        Message.Send(0, oPlayer.Index, 0, "You have respawned!")
    end
end
```

---

### onMonsterKill

```lua
function onMonsterKill(oPlayer, oTarget)
```

**Type:** Async

**Called when:** Player kills monster

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `oPlayer` | object (stObject) | Player who killed monster |
| `oTarget` | Monster | Monster that was killed |

**Usage:**
```lua
function onMonsterKill(oPlayer, oTarget)
    if oPlayer ~= nil and oTarget ~= nil then
        Log.Add(string.format("%s killed monster %d", 
            oPlayer.Name, oTarget.Class))
        
        -- Award bonus for specific monsters
        if oTarget.Class == 275 then  -- Golden Goblin
            Player.SetMoney(oPlayer.Index, 1000000, false)
            Message.Send(0, oPlayer.Index, 1, "Golden Goblin bonus: 1kk zen!")
        end
    end
end
```

---

### onMonsterDie

```lua
function onMonsterDie(oPlayer, oTarget)
```

**Type:** Async

**Called when:** Monster dies

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `oPlayer` | object (stObject) | Player who killed (may be nil) |
| `oTarget` | Monster | Monster that died |

**Usage:**
```lua
function onMonsterDie(oPlayer, oTarget)
    if oTarget ~= nil then
        Log.Add(string.format("Monster %d died", oTarget.Class))
        
        if oPlayer ~= nil then
            Log.Add(string.format("Killed by: %s", oPlayer.Name))
        end
    end
end
```

---

### onMonsterSpawn

```lua
function onMonsterSpawn(oMonster)
```

> ⚠️ **Not available in s6** - This callback does not exist in the s6 build.

**Type:** Async

**Called when:** Monster spawns on map

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `oMonster` | object (stObject) | Monster that spawned |

**Usage:**
```lua
function onMonsterSpawn(oMonster)
    if oMonster ~= nil then
        Log.Add(string.format("Monster %d spawned at map %d", 
            oMonster.Class, oMonster.MapNumber))
    end
end
```

---

### onMonsterRespawn

```lua
function onMonsterRespawn(oMonster)
```

**Type:** Async

**Called when:** Monster respawns after death

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `oMonster` | object (stObject) | Monster that respawned |

**Usage:**
```lua
function onMonsterRespawn(oMonster)
    if oMonster ~= nil then
        Log.Add(string.format("Monster %d respawned", oMonster.Class))
    end
end
```

---

### onUseDurationSkill

```lua
function onUseDurationSkill(oPlayer, aTargetIndex, iSkill, btX, btY, btDir)
```

**Type:** Sync (can prevent action)

**Called when:** Player uses a duration-based skill

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `oPlayer` | object (stObject) | Player using the skill |
| `aTargetIndex` | integer | Object index of the target |
| `iSkill` | integer | Skill number |
| `btX` | integer | Target X coordinate |
| `btY` | integer | Target Y coordinate |
| `btDir` | integer | Direction |

**Return value:** Return non-zero to block the skill.

**Usage:**
```lua
function onUseDurationSkill(oPlayer, aTargetIndex, iSkill, btX, btY, btDir)
    if oPlayer ~= nil then
        Log.Add(string.format("%s used duration skill %d on target %d", oPlayer.Name, iSkill, aTargetIndex))
    end
    return 0 -- allow
end
```

---

### onUseNormalSkill

```lua
function onUseNormalSkill(oPlayer, oTarget, iSkill)
```

**Type:** Sync (can prevent action)

**Called when:** Player uses a normal (instant) skill on a target

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `oPlayer` | object (stObject) | Player using the skill |
| `oTarget` | object (stObject) | Target of the skill |
| `iSkill` | integer | Skill number |

**Return value:** Return non-zero to block the skill.

**Usage:**
```lua
function onUseNormalSkill(oPlayer, oTarget, iSkill)
    if oPlayer ~= nil and oTarget ~= nil then
        Log.Add(string.format("%s used skill %d on %s", oPlayer.Name, iSkill, oTarget.Name))
    end
    return 0 -- allow
end
```

---

### onShieldEffectSend

```lua
function onShieldEffectSend(oPlayer, oTarget, iAttackDamage, iReduceLife, iReduceShield, bReduceShieldGage)
```

**Type:** Sync (can take the effect over)

**Called when:** Shield (SD) damage has been worked out and the server is about to decide whether to show the shield-break effect

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `oPlayer` | object (stObject) | Attacker |
| `oTarget` | object (stObject) | Defender whose shield is taking the hit |
| `iAttackDamage` | int64 | Damage of the hit before the shield split |
| `iReduceLife` | int64 | Part of it going to HP |
| `iReduceShield` | int64 | Part of it going to SD |
| `bReduceShieldGage` | bool | Whether the hit reduces the shield gauge |

**Return value:**

| Return | Effect |
|--------|--------|
| `1` | Take the effect over - the server sends effect 17 to the defender and skips its own decision |
| `0` or `nil` | Leave it to the server, which shows the effect only past its own damage threshold |

**Notes:**
- Reached from normal attacks, Dark Spirit and Muun attacks alike, so one handler covers all three.
- Returning `1` does not change the damage. It only decides who shows the effect.
- On Chaos Castle maps the server sends nothing even on `1`, the same as it does for its own effect.

**Usage:**
```lua
function onShieldEffectSend(oPlayer, oTarget, iAttackDamage, iReduceLife, iReduceShield, bReduceShieldGage)
    if oTarget == nil then return 0 end

    -- Show the break effect on every hit that touches SD, not just the heavy ones
    if iReduceShield > 0 then
        return 1
    end

    return 0
end
```

---

## Shop & Trading

### onShopBuyItem

```lua
function onShopBuyItem(oPlayer, oItem)
```

**Type:** Sync

**Called when:** Player buys item from NPC shop, for Zen or Ruud

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `oPlayer` | object (stObject) | Player buying item |
| `oItem` | object (ItemInfo) | Item being purchased |

**Notes:**
- Called after the purchase is done, so it cannot prevent it; the return value is ignored.
- Ruud shop (since 21.2.3.8 S and 22.1.1.0 T2): called only for a successful purchase, `oItem` is the item bought with its options already rolled.

**Usage:**
```lua
function onShopBuyItem(oPlayer, oItem)
    if oPlayer ~= nil and oItem ~= nil then
        local itemAttr = Item.GetAttr(oItem.Type)
        if itemAttr ~= nil then
            local itemName = itemAttr:GetName()
            Log.Add(string.format("%s bought: %s", oPlayer.Name, itemName))
        end
    end
end
```

---

### onShopSellItem

```lua
function onShopSellItem(oPlayer, oItem)
```

**Type:** Sync (can prevent sale)

**Called when:** Player sells item to NPC shop

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `oPlayer` | object (stObject) | Player selling item |
| `oItem` | object (ItemInfo) | Item being sold |

**Usage:**
```lua
function onShopSellItem(oPlayer, oItem)
    if oPlayer ~= nil and oItem ~= nil then
        local itemAttr = Item.GetAttr(oItem.Type)
        if itemAttr ~= nil then
            local itemName = itemAttr:GetName()
            Log.Add(string.format("%s sold: %s", oPlayer.Name, itemName))
        end
    end
end
```

---

### onShopSellEventItem

```lua
function onShopSellEventItem(oPlayer, oItem)
```

> ⚠️ **Not available in s6** - This callback does not exist in the s6 build.

**Type:** Async

**Called when:** Player sells event item to NPC

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `oPlayer` | object (stObject) | Player selling event item |
| `oItem` | object (ItemInfo) | Event item being sold |

**Usage:**
```lua
function onShopSellEventItem(oPlayer, oItem)
    if oPlayer ~= nil and oItem ~= nil then
        Log.Add(string.format("%s sold event item: %d", 
            oPlayer.Name, oItem.Type))
    end
end
```

---

### onMossMerchantUse

```lua
function onMossMerchantUse(oPlayer, iSectionId)
```

**Type:** Sync (can prevent action)

**Called when:** Player interacts with Moss the Merchant

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `oPlayer` | object (stObject) | Player using Moss |
| `iSectionId` | integer | Section/action ID selected by the player |

**Return value:** Return non-zero to block the action.

**Usage:**
```lua
function onMossMerchantUse(oPlayer, iSectionId)
    if oPlayer ~= nil then
        Log.Add(string.format("%s used Moss section %d", oPlayer.Name, iSectionId))
    end
    return 0 -- allow
end
```

---

## Cash Shop (X-Shop)

These are **Sync** guards fired from the in-game Cash Shop (X-Shop). Return `0` to allow
the action; return non-zero to block it - that value becomes the result code sent to the
client. Two object types are passed in: `CashShopItemList` (the shop row) and
`CashShopItemInfo` (the item template), both described at the end of this section.

### onCashShopItemBuy

```lua
function onCashShopItemBuy(oPlayer, oItemList, oItemInfo)
```

**Type:** Sync (return non-zero to block)

**Called when:** Player buys a single (non-package) cash shop item

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `oPlayer` | object (stObject) | Buyer |
| `oItemList` | CashShopItemList | The shop row being bought |
| `oItemInfo` | CashShopItemInfo | The item template |

**Returns:** integer - `0` to allow, non-zero to block (sent to the client as the result code)

**Usage:**
```lua
function onCashShopItemBuy(oPlayer, oItemList, oItemInfo)
    if oPlayer ~= nil then
        Log.Add(string.format("%s buying cash item %d for %d",
            oPlayer.Name, oItemInfo:GetItemCode(), oItemList.Price))
    end
    return 0
end
```

---

### onCashShopPackageBuy

```lua
function onCashShopPackageBuy(oPlayer, oItemList)
```

**Type:** Sync (return non-zero to block)

**Called when:** Player buys a cash shop package

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `oPlayer` | object (stObject) | Buyer |
| `oItemList` | CashShopItemList | The package row (PackageID > 0) |

**Returns:** integer - `0` to allow, non-zero to block

---

### onCashShopItemGift

```lua
function onCashShopItemGift(oPlayer, oItemList, oItemInfo, szTargetName, szGiftMessage)
```

**Type:** Sync (return non-zero to block)

**Called when:** Player gifts a single cash shop item to another account

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `oPlayer` | object (stObject) | Sender |
| `oItemList` | CashShopItemList | The shop row being gifted |
| `oItemInfo` | CashShopItemInfo | The item template |
| `szTargetName` | string | Recipient account name |
| `szGiftMessage` | string | Gift message |

**Returns:** integer - `0` to allow, non-zero to block

---

### onCashShopPackageGift

```lua
function onCashShopPackageGift(oPlayer, oItemList, szTargetName, szGiftMessage)
```

**Type:** Sync (return non-zero to block)

**Called when:** Player gifts a cash shop package to another account

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `oPlayer` | object (stObject) | Sender |
| `oItemList` | CashShopItemList | The package row (PackageID > 0) |
| `szTargetName` | string | Recipient account name |
| `szGiftMessage` | string | Gift message |

**Returns:** integer - `0` to allow, non-zero to block

---

### onCashShopItemUse

```lua
function onCashShopItemUse(oPlayer, iUniqueCode, iAuthCode, iItemID)
```

**Type:** Sync (return non-zero to block)

**Called when:** Player uses an item from the cash (gift) inventory

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `oPlayer` | object (stObject) | Player using the item |
| `iUniqueCode` | integer | Cash item unique code |
| `iAuthCode` | integer | Cash item auth code |
| `iItemID` | integer | Cash item ID |

**Returns:** integer - `0` to allow, non-zero to block

---

### CashShopItemList

The shop row passed to the buy/gift callbacks. All fields are read-only.

| Field / Method | Type | Description |
|----------------|------|-------------|
| `Guid` | integer | Row GUID |
| `ItemIndex` | integer | Item index |
| `ItemSubIndex` | integer | Item sub-index |
| `ItemOptionSelect` | integer | Selected option |
| `PackageID` | integer | Package id (0 when not a package) |
| `CoinType` | integer | Currency type |
| `Price` | integer | Price |
| `ItemInfoGUID` | integer | Linked `CashShopItemInfo` GUID |
| `ItemInfoID` | integer | Linked `CashShopItemInfo` ID |
| `Category` | integer | Shop category |
| `GoblinPoint` | integer | Goblin point value |
| `EnableForSale` | integer | Sellable flag |
| `EnableForGift` | integer | Giftable flag |
| `RandomItemPackage` | integer | Random-item package flag |
| `IsPackage()` | boolean | True when `PackageID > 0` |

---

### CashShopItemInfo

The item template passed to the single-item buy/gift callbacks. All fields are read-only.

| Field / Method | Type | Description |
|----------------|------|-------------|
| `GUID` | integer | Item-info GUID |
| `ID` | integer | Item-info ID |
| `ItemGroup` | integer | Item group |
| `ItemIndex` | integer | Item index within the group |
| `ItemLevel` | integer | Item level |
| `Durability` | integer | Durability |
| `Skill` | integer | Skill flag |
| `Luck` | integer | Luck flag |
| `Option` | integer | Option level |
| `SetOption` | integer | Ancient/set option |
| `SocketCount` | integer | Socket count |
| `Attribute` | integer | Item attribute |
| `Type` | integer | Item type |
| `Duration` | integer | Period/expiry time |
| `Rank` | integer | Item rank |
| `GetItemCode()` | integer | Full item code, `ITEMGET(ItemGroup, ItemIndex)` |
| `GetDescription()` | string | Item description text |
| `GetExc(index)` | integer | Excellent option, index `1..MAX_ITEM_EXC_OPTION` (-1 if out of range) |
| `GetSocket(index)` | integer | Socket option, index `1..MAX_SOCKET_OPTION` (-1 if out of range) |
| `GetOptSlot(index)` | integer | Option slot, index `1..MAX_OPTSLOT` (-1 if out of range) |

---

## Database Queries

Both callbacks in this section live in `CallbacksDB.lua`.

### onDSDBQueryReceive

```lua
function onDSDBQueryReceive(iUserIndex, iQueryNumber, btIsLastPacket, iCurrentRow, btColumnCount, btCurrentPacket, oRow)
```

**Type:** Async

**Called when:** the result of `DB.CallDS` (or of the deprecated `DB.QueryDS`) arrives from the DataServer

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `iUserIndex` | int | Player index who initiated query |
| `iQueryNumber` | int | Query identifier number |
| `btIsLastPacket` | bool | `1` if last packet, `0` if more coming |
| `iCurrentRow` | int | Current row number in packet |
| `btColumnCount` | int | Total columns in result |
| `btCurrentPacket` | int | Current packet number |
| `oRow` | object (LuaQueryResultDS) | One column value; `nil` on the single call an empty result produces |

**Usage:**
```lua
function onDSDBQueryReceive(iUserIndex, iQueryNumber, btIsLastPacket, iCurrentRow, btColumnCount, btCurrentPacket, oRow)
    if oRow ~= nil then
        local columnName = oRow:GetColumnName()
        local value = oRow:GetValue()
        
        Log.Add(string.format("Query %d: %s = %s", iQueryNumber, columnName, value))
        
        if btIsLastPacket == 1 then
            Log.Add(string.format("Query %d complete", iQueryNumber))
        end
    end
end
```

**See:** [Database-Structures](Database-Structures) for detailed examples

---

### onJSDBQueryReceive

```lua
function onJSDBQueryReceive(iUserIndex, iQueryNumber, btIsLastPacket, iCurrentRow, btColumnCount, btCurrentPacket, oRow)
```

**Type:** Async

**Called when:** the result of `DB.CallJS` (or of the deprecated `DB.QueryJS`) arrives from the JoinServer

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `iUserIndex` | int | Player index who initiated query |
| `iQueryNumber` | int | Query identifier number |
| `btIsLastPacket` | bool | `1` if last packet, `0` if more coming |
| `iCurrentRow` | int | Current row number in packet |
| `btColumnCount` | int | Total columns in result |
| `btCurrentPacket` | int | Current packet number |
| `oRow` | object (LuaQueryResultJS) | One column value; `nil` on the single call an empty result produces |

**Usage:**
```lua
function onJSDBQueryReceive(iUserIndex, iQueryNumber, btIsLastPacket, iCurrentRow, btColumnCount, btCurrentPacket, oRow)
    if oRow ~= nil then
        local columnName = oRow:GetColumnName()
        local value = oRow:GetValue()
        
        Log.Add(string.format("Query %d: %s = %s", iQueryNumber, columnName, value))
        
        if btIsLastPacket == 1 then
            Log.Add(string.format("Query %d complete", iQueryNumber))
        end
    end
end
```

**See:** [Database-Structures](Database-Structures) for detailed examples

---

## Best Practices

### 1. Always Check for nil

```lua
function onPlayerLogin(oPlayer)
    if oPlayer ~= nil then
        -- Safe to access player
    end
end
```

### 2. Sync Callbacks Must Be Fast

```lua
function onShopBuyItem(oPlayer, oItem)
    -- ✅ Quick validation
    if oPlayer == nil or oItem == nil then
        return
    end
    
    -- ❌ Don't do heavy processing
    -- ❌ Don't call database queries
    -- ❌ Don't iterate thousands of items
end
```

### 3. Use Async for Heavy Operations

```lua
function onPlayerLogin(oPlayer)
    if oPlayer ~= nil then
        -- ✅ Async - safe for DB calls (Custom_LoadData is your procedure on the MuOnline database)
        DB.CallDS(oPlayer.Index, 1001, "Custom_LoadData", oPlayer.Name)
    end
end
```

### 4. Clean Up on Disconnect

```lua
function onPlayerDisconnect(oPlayer)
    if oPlayer ~= nil then
        -- Clear timers
        for i = 0, 2 do
            ActionTick.Clear(oPlayer.Index, i)
        end
        
        -- Remove from global tables
        g_ActivePlayers[oPlayer.Index] = nil
        g_QuestData[oPlayer.Index] = nil
    end
end
```

### 5. Handle Database Results Properly

```lua
-- Call a procedure (Custom_GetLevel is yours: SELECT cLevel AS Level FROM Character WHERE Name = @Name)
function onPlayerLogin(oPlayer)
    DB.CallDS(oPlayer.Index, 1, "Custom_GetLevel", oPlayer.Name)
end

-- Handle results
function onDSDBQueryReceive(iUserIndex, iQueryNumber, btIsLastPacket, iCurrentRow, btColumnCount, btCurrentPacket, oRow)
    if iQueryNumber == 1 and oRow ~= nil then
        local columnName = oRow:GetColumnName()
        local value = oRow:GetValue()
        
        if columnName == "Level" then
            Log.Add(string.format("Player level: %s", value))
        end
    end
end
```

---

## See Also

- [PLAYER](Player-Structure) - Player object structure
- [ITEM](Item-Structures) - Item structures
- [DATABASE](Database-Structures) - Database query structures
- [GLOBAL_FUNCTIONS](Global-Functions) - All server functions
