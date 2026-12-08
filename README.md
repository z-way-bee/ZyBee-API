# ZyBee Lua API Reference

This document describes every function, object, property, and constant available to ZyBee Lua scripts.

- [1. Overview and conventions](#1-overview-and-conventions)
- [2. Quick start](#2-quick-start)
- [3. Global functions and variables](#3-global-functions-and-variables)
- [4. Events](#4-events)
- [5. Bot](#5-bot)
- [6. World](#6-world)
- [7. World entities: Player, Tile, NetObject, NPC](#7-world-entities)
- [8. Inventory and items](#8-inventory-and-items)
- [9. Packets and variants](#9-packets-and-variants)
- [10. HTTP](#10-http)
- [11. Webhook](#11-webhook)
- [12. Reference tables](#12-reference-tables)
- [13. Known limitations](#13-known-limitations)

---

## 1. Overview and conventions

### Runtime

- Scripts run on **Lua 5.5**, one script thread per bot.
- Available libraries: the Lua base library plus `table`, `string`, `math`, and `io`.
- **Not available:** `os`, `require` / `package`, `coroutine`, `utf8`, `debug`. For example, `os.time()` and `os.clock()` do not exist.
- File functions (`read`, `write`, `append`) and `io` can access any path the app can access. Do not write tokens, passwords, or webhook URLs to shared files.

### Property access

Every property table in this document has an **Access** column:

| Access | Meaning |
| --- | --- |
| **R** | Read only. Assigning to it raises a Lua error. |
| **R/W** | Read and write. |

Objects returned by `getWorld()`, `getInventory()`, `getLocal()`, `getInfo()` and similar are **snapshots**. They are read only and do not update after you receive them. Call the getter again to get fresh data.

### Types

| Type | Meaning |
| --- | --- |
| `number` | Any Lua number. |
| `integer` | A whole number. Passing a fractional value (for example `1.5`) raises an error. |
| `uint` | A non-negative integer. Negative values raise an error unless noted. |
| `string`, `boolean`, `table`, `function` | Standard Lua types. |
| `T[]` | A one-based sequence of `T`. |
| `T \| nil` | Returns `nil` when nothing is found. |

### Coordinates and units

- `x`, `y` parameters are **tile coordinates** (absolute) unless stated otherwise.
- `Player.posx` / `Player.posy` and `NetObject.x` / `NetObject.y` are **pixels**. Divide by 32 and floor to get the tile.
- `dx`, `dy` and `moveLeft/Right/Up/Down` counts are **tile offsets** relative to the bot.
- Radii passed to `collect` and `collectObject` are in **tiles**.
- All durations are **milliseconds** unless stated otherwise. `listenEvents` is the exception and uses seconds.

### Blocking behavior

Calls on the `Bot` object are synchronous. The script waits until the bot has handled the call, including built-in delays (`walk_delay`, `place_delay`, `collect` interval). `findPath`, `collect`, `HttpClient:request`, `sleep`, and `listenEvents` can take a long time. Delays may include random jitter configured in the app.

### Sequences

`World.tiles`, `World.objects`, `World.players`, `World.npcs`, `getTiles()`, `getObjects()`, `getPlayers()` and `getNPCs()` return **read-only sequences**. They support `#seq`, `seq[i]` (one-based), `pairs`, and `ipairs`. They do **not** work with `table.sort`, `table.insert`, `table.unpack`, or `next`. Copy the items into a normal table first if you need those.

`Inventory.items`, `Inventory:getItems()`, `getInfos()` and `Bot:getPath()` return normal Lua tables.

---

## 2. Quick start

```lua
local bot = getBot()

if not bot:isInWorld("START") then
    bot:warp("START")
    sleep(3000)
end

local world = getWorld()
if world == nil then return end

print("World: " .. world.name)
print("Gems: " .. bot.gem_count)

local dirt = getInventory():getItem(2)
if dirt ~= nil then
    print("Dirt: " .. dirt.count)
end
```

Methods use a colon (`bot:say("hi")`). Properties use a dot (`bot.auto_collect = false`).

---

## 3. Global functions and variables

### 3.1 Script and file functions

#### `sleep(ms)`

Pauses the script. Returns early with a script stop if the user stops the script.

| Parameter | Type | Required | Description |
| --- | --- | --- | --- |
| `ms` | uint | yes | Duration in milliseconds. |

**Returns:** nothing.

```lua
sleep(math.random(200, 300))
```

#### `print(value)`

Writes a line to the bot log (prefixed with `[Lua]`).

| Parameter | Type | Required | Description |
| --- | --- | --- | --- |
| `value` | string, number, or boolean | yes | Value to print. |

**Returns:** nothing.

Notes:
- Only the **first argument** is printed. Extra arguments are ignored. Join values with `..` instead.
- Other types (`nil`, table, userdata) print as `[Tipe data tidak bisa di-print]`.

```lua
print("Found item ID: " .. id)      -- correct
print("Found item ID:", id)         -- prints only the first string
```

#### `read(path)`

Reads an entire file.

| Parameter | Type | Required | Description |
| --- | --- | --- | --- |
| `path` | string | yes | File path. |

**Returns:** `string`. Raises an error if the file does not exist or is not valid UTF-8.

#### `write(path, content)`

Writes a file, replacing it if it exists.

| Parameter | Type | Required | Description |
| --- | --- | --- | --- |
| `path` | string | yes | File path. |
| `content` | string | yes | Text to write. |

**Returns:** nothing. Raises an error on failure.

#### `append(path, content)`

Appends text to a file. Creates the file if it does not exist.

| Parameter | Type | Required | Description |
| --- | --- | --- | --- |
| `path` | string | yes | File path. |
| `content` | string | yes | Text to append. |

**Returns:** nothing. Raises an error on failure.

#### `removeColor(text)`

Removes Growtopia color codes. Each backtick and the single character after it are removed.

| Parameter | Type | Required | Description |
| --- | --- | --- | --- |
| `text` | string | yes | Text to clean. |

**Returns:** `string`.

```lua
print(removeColor("`2Hello `wWorld"))   -- Hello World
```

#### `clearConsole()`

Clears the bot console. **Returns:** nothing.

#### `getUsername()`

**Returns:** `string`. The bot's GrowID.

### 3.2 Bot and world shortcuts

These globals are shortcuts for calls on the bot or the current world.

| Function | Returns | Equivalent to |
| --- | --- | --- |
| `getBot()` | `Bot` | The bot that owns this script. |
| `getLocal()` | `Player` | `getBot():getLocal()` |
| `getWorld()` | `World \| nil` | `getBot():getWorld()` |
| `getInventory()` | `Inventory` | `getBot():getInventory()` |
| `buy(pack_id)` | nothing | `getBot():buy(pack_id)` |
| `getPlayer(key)` | `Player \| nil` | `getWorld():getPlayer(key)` |
| `getPlayers()` | `Player[]` | `getWorld():getPlayers()` |
| `getTile(x, y)` | `Tile \| nil` | `getWorld():getTile(x, y)` |
| `getTiles()` | `Tile[]` | `getWorld():getTiles()` |
| `getObject(oid)` | `NetObject \| nil` | `getWorld():getObject(oid)` |
| `getObjects()` | `NetObject[]` | `getWorld():getObjects()` |
| `getNPC(id)` | `NPC \| nil` | `getWorld():getNPC(id)` |
| `getNPCs()` | `NPC[]` | `getWorld():getNPCs()` |

When the bot is not in a world, the single-value lookups return `nil` and the list functions return an empty table. See section 6 for parameter details.

`hasAccess(x, y)` exists as a global but currently raises an error when the bot is in a world. See [Known limitations](#13-known-limitations).

### 3.3 Item catalog

#### `getInfo(key)`

Looks up an item definition.

| Parameter | Type | Required | Description |
| --- | --- | --- | --- |
| `key` | integer or string | yes | Item ID, a numeric string such as `"7188"`, or an item name. |

**Returns:** `ItemInfo | nil`.

```lua
local info = getInfo(7188)
if info then print("Hits to break: " .. info.strength) end
```

#### `getInfos()`

**Returns:** `ItemInfo[]`. A normal one-based table containing every item definition. The table is large; call it once and keep the result.

### 3.4 Store packs

| Variable | Type | Description |
| --- | --- | --- |
| `packs` | string | Raw pack list. One pack per line in `Name:PackID:Gems:Items` format. Lines starting with `--` are comments. |
| `PackDB` | table | Parsed packs keyed by `pack_id` (for example `PackDB["small_lock"]`). |
| `PackNames` | table | The same entries keyed by display name. |

Each entry in `PackDB` / `PackNames`:

| Field | Type | Description |
| --- | --- | --- |
| `name` | string | Display name. |
| `pack_id` | string | ID to pass to `buy()`. |
| `gems` | number | Gem price (`0` if empty). |
| `items` | table | Item IDs in the pack. Entries that are not numbers stay as strings (for example `"nul"`). |
| `items_raw` | string | Original comma-separated item text. |

```lua
local p = PackDB["small_lock"]
print(p.name .. " costs " .. p.gems .. " gems")
getBot():buy(p.pack_id)
```

### 3.5 Executor variables

When a script is sent from the Executor tab, these globals are defined before it runs. They are **not defined** when a script starts from anywhere else.

| Variable | Type | Description |
| --- | --- | --- |
| `BOT_INDEX` | integer | This bot's position (1, 2, 3, ...) among the bots receiving the script. |
| `BOT_COUNT` | integer | How many bots received the script. |
| `BOT_ID` | integer | Internal bot ID. |

```lua
local worlds = { "AAA", "BBB", "CCC" }
getBot():warp(worlds[BOT_INDEX] or worlds[1])
```

### 3.6 Iteration helpers

`pairs(t)` and `ipairs(t)` are wrapped so they work on read-only sequences. For normal tables they behave like the standard functions.

---

## 4. Events

Events are delivered only while your script is inside `listenEvents()`. Register handlers first.

- There is **one handler per event type**. Registering a second handler for the same type replaces the first.
- An error raised inside a handler is **discarded silently**. Wrap handler bodies in `pcall` if you need to see errors.

### Event constants

| Constant | Value | Handler signature |
| --- | --- | --- |
| `Event.variantlist` | `1` | `function(vl: VariantList, net_id: integer)` |
| `Event.gameupdate` | `2` | `function(pkt: GameUpdatePacket)` |
| `Event.gamemessage` | `3` | `function(text: string)` |

### `addEvent(etype, fn)`

Registers or replaces a handler.

| Parameter | Type | Required | Description |
| --- | --- | --- | --- |
| `etype` | integer | yes | One of the `Event.*` constants. |
| `fn` | function | yes | Handler. |

**Returns:** nothing.

### `removeEvent(etype)`

Removes the handler for one event type. **Parameter:** `etype` (integer, required). **Returns:** nothing.

### `removeEvents()`

Removes all handlers. **Returns:** nothing.

### `listenEvents(secs)`

Blocks and delivers incoming events to your handlers.

| Parameter | Type | Required | Description |
| --- | --- | --- | --- |
| `secs` | number | no | How long to listen, in **seconds** (fractions allowed). If omitted, listens until stopped. |

**Returns:** nothing. It returns when the time is up, when `unlistenEvents()` is called, or when the script is stopped.

### `unlistenEvents()`

Makes the running `listenEvents()` return on its next iteration. Call it from inside a handler. **Returns:** nothing.

### Example

```lua
addEvent(Event.variantlist, function(vl, net_id)
    local name = vl:get(0):getString()
    if name == "OnConsoleMessage" then
        print(vl:get(1):getString())
    end
end)

addEvent(Event.gamemessage, function(text)
    if text:find("quit") then unlistenEvents() end
end)

listenEvents(30)
```

---

## 5. Bot

The object returned by `getBot()`.

### 5.1 Properties

| Property | Type | Access | Description |
| --- | --- | --- | --- |
| `name` | string | R | The bot's GrowID. |
| `status` | string | R | Connection status. See [Status values](#status-values). |
| `gem_count` | integer | R | Current gem balance. |
| `auto_collect` | boolean | R/W | Automatically pick up nearby dropped items. |
| `ignore_gems` | boolean | R/W | Skip gems (item ID `112`) when collecting. |
| `ignore_essences` | boolean | R/W | Skip essences (item IDs `5024`, `5026`, `5028`, `5030`) when collecting. |
| `auto_leave_on_mod` | boolean | R/W | Leave the world automatically when a moderator appears. |
| `auto_ban` | boolean | R/W | Send `/ban <name>` whenever another player enters the world. |
| `collect_interval` | uint | R/W | Auto-collect tick interval in ms. Default `500`. |
| `collect_range` | uint | R/W | Auto-collect radius in tiles. Assigned values are clamped to `1`-`5`. Default `3`. |
| `collect_path_check` | boolean | R/W | Skip objects that the bot has no walkable path to. |
| `reconnect_interval` | uint | R/W | Delay in ms before reconnecting after a disconnect. `0` reconnects immediately. Default `5000`. |
| `place_delay` | uint | R/W | Delay in ms between place / punch actions. |
| `walk_delay` | uint | R/W | Delay in ms between movement steps. |

Writing `auto_collect`, `place_delay`, or `walk_delay` also updates the app dashboard.

```lua
local bot = getBot()
bot.auto_collect = false
bot.place_delay = 150
```

### 5.2 Information methods

| Method | Returns | Description |
| --- | --- | --- |
| `bot:getWorld()` | `World \| nil` | Snapshot of the current world, or `nil` if not in one. |
| `bot:getInventory()` | `Inventory` | Snapshot of the inventory. |
| `bot:getLogin()` | `Login` | Login info (`mac`). |
| `bot:getLocal()` | `Player` | The bot's own player. Only `name`, `netid`, `userid`, `posx`, `posy` are filled; `country` and `roleicon` are empty strings and `avatarFlags` is `0`. Raises an error if the bot cannot respond. |
| `bot:getPing()` | integer | Current ping in ms. |
| `bot:getCaptcha()` | `nil` | Reserved. Always returns `nil`. |

#### `bot:isInWorld([name])`

| Parameter | Type | Required | Description |
| --- | --- | --- | --- |
| `name` | string | no | World name to check. Case-insensitive. If omitted, checks whether the bot is in any world. |

**Returns:** `boolean`.

#### `bot:isInTile(x, y)`

| Parameter | Type | Required | Description |
| --- | --- | --- | --- |
| `x` | uint | yes | Tile X. |
| `y` | uint | yes | Tile Y. |

**Returns:** `boolean`. `true` if the bot is standing exactly on that tile.

#### `bot:getPath(x, y)`

Calculates a walkable path without moving.

| Parameter | Type | Required | Description |
| --- | --- | --- | --- |
| `x` | uint | yes | Destination tile X. |
| `y` | uint | yes | Destination tile Y. |

**Returns:** `table` of `{ x = integer, y = integer }` nodes, one-based. Empty when there is no path or the bot is not in a world.

```lua
local path = getBot():getPath(50, 23)
print("Steps: " .. #path)
```

### 5.3 Network methods

#### `bot:connect()`

Starts a manual reconnect. Connects even if auto-reconnect is off. **Returns:** `true`.

#### `bot:disconnect()`

Disconnects from the server. **Returns:** nothing.

#### `bot:sendRaw(pkt)`

Sends a game update packet.

| Parameter | Type | Required | Description |
| --- | --- | --- | --- |
| `pkt` | `GameUpdatePacket` | yes | Packet built with `GameUpdatePacket.new()`. |

**Returns:** nothing.

#### `bot:sendPacket(ptype, text)`

Sends a text packet. Every call is also written to the bot console.

| Parameter | Type | Required | Description |
| --- | --- | --- | --- |
| `ptype` | integer | yes | `2` = text packet, `3` = game message. Any other value does nothing. |
| `text` | string | yes | Packet body. |

**Returns:** nothing.

```lua
getBot():sendPacket(2, "action|input\n|text|hello\n")
```

#### `bot:setMac(mac)`

| Parameter | Type | Required | Description |
| --- | --- | --- | --- |
| `mac` | string | yes | New MAC address. |

**Returns:** nothing. Also updates `getLogin().mac`.

### 5.4 World actions

#### `bot:warp(name[, id])`

Requests to join a world.

| Parameter | Type | Required | Description |
| --- | --- | --- | --- |
| `name` | string | yes | World name. |
| `id` | string | no | Door ID inside the world. Default `""` (main door). |

**Returns:** nothing. It does not wait for the join to finish; check `isInWorld(name)` afterwards.

```lua
getBot():warp("WFCCJ", "ZZ1612")
```

#### `bot:say(text)`

Sends a chat message or slash command (for example `"/ban name"`).

| Parameter | Type | Required | Description |
| --- | --- | --- | --- |
| `text` | string | yes | Message. |

**Returns:** nothing.

#### `bot:leaveWorld()`

Leaves the current world. **Returns:** nothing.

#### `bot:respawn()`

Requests a respawn. **Returns:** nothing.

#### `bot:active(x, y)`

Activates (uses) the tile at the given position, for example a door.

| Parameter | Type | Required | Description |
| --- | --- | --- | --- |
| `x` | integer | yes | Tile X. |
| `y` | integer | yes | Tile Y. |

**Returns:** nothing.

#### `bot:enter([pass])`

| Parameter | Type | Required | Description |
| --- | --- | --- | --- |
| `pass` | string | no | Text to send as input. |

**Returns:** nothing.

- Without `pass`: activates the tile the bot is standing on (enters a door under the bot).
- With `pass`: sends `pass` as typed input (for example to answer a password prompt). It does not activate a door.

### 5.5 Tile actions

All coordinates are absolute tile coordinates. Each action waits `place_delay`.

#### `bot:place(x, y, item_id)`

Places an item.

| Parameter | Type | Required | Description |
| --- | --- | --- | --- |
| `x` | integer | yes | Tile X. |
| `y` | integer | yes | Tile Y. |
| `item_id` | uint | yes | Item to place. |

**Returns:** nothing. If the bot does not own the item, nothing is sent and a message is written to the console (no Lua error).

#### `bot:hit(x, y)`

Punches a tile.

| Parameter | Type | Required | Description |
| --- | --- | --- | --- |
| `x` | integer | yes | Tile X. |
| `y` | integer | yes | Tile Y. |

**Returns:** nothing.

#### `bot:wrench(x, y)`

Wrenches a tile. Same parameters as `hit`. **Returns:** nothing.

#### `bot:wrenchPlayer(net_id)`

| Parameter | Type | Required | Description |
| --- | --- | --- | --- |
| `net_id` | uint | yes | Net ID of the player (`Player.netid`). |

**Returns:** nothing.

```lua
-- place, then break, a block above the bot's position
getBot():place(targetX, targetY, blockID)
sleep(math.random(delayPlace, delayPlace + 50))
getBot():hit(targetX, targetY)
```

### 5.6 Inventory methods

| Method | Parameters | Description |
| --- | --- | --- |
| `bot:wear(item_id)` | `item_id` (uint, required) | Equips an item. |
| `bot:unwear(item_id)` | `item_id` (uint, required) | Unequips an item. |
| `bot:use(item_id)` | `item_id` (uint, required) | Alias of `wear`. |
| `bot:drop(item_id, count)` | `item_id` (uint), `count` (uint), both required | Drops items into the world. |
| `bot:trash(item_id, count)` | `item_id` (uint), `count` (uint), both required | Permanently destroys items. |
| `bot:fastDrop(item_id, count)` | `item_id` (uint), `count` (uint), both required | Drops by sending the drop confirmation directly. |
| `bot:fastTrash(item_id, count)` | `item_id` (uint), `count` (uint), both required | Trashes by sending the trash confirmation directly. |
| `bot:buy(pack_id)` | `pack_id` (string, required) | Buys a store pack by ID, for example `"small_lock"`. See `PackDB`. |

All of these return nothing.

```lua
local inv = getInventory()
getBot():drop(blockId, inv:findItem(blockId))
```

### 5.7 Movement

Movement methods move the bot **directly** to the target tile and then wait `walk_delay`. They do not check for collisions or walls. A target with a negative coordinate is ignored. Use `findPath` for obstacle-aware movement.

| Method | Parameters | Description |
| --- | --- | --- |
| `bot:moveTo(dx, dy)` | `dx` (integer), `dy` (integer), required | Moves by an offset from the current tile. |
| `bot:moveTile(x, y)` | `x` (integer), `y` (integer), required | Moves to an absolute tile. |
| `bot:moveLeft([n])` | `n` (integer, default `1`) | Moves left `n` tiles. |
| `bot:moveRight([n])` | `n` (integer, default `1`) | Moves right `n` tiles. |
| `bot:moveUp([n])` | `n` (integer, default `1`) | Moves up `n` tiles (Y decreases). |
| `bot:moveDown([n])` | `n` (integer, default `1`) | Moves down `n` tiles (Y increases). |

All of these return nothing.

#### `bot:setDirection(facing_left)`

| Parameter | Type | Required | Description |
| --- | --- | --- | --- |
| `facing_left` | boolean | yes | `true` faces left, `false` faces right. |

**Returns:** nothing.

#### `bot:findPath(x, y)`

Walks to a tile along a calculated path.

| Parameter | Type | Required | Description |
| --- | --- | --- | --- |
| `x` | uint | yes | Destination tile X. |
| `y` | uint | yes | Destination tile Y. |

**Returns:** nothing.

**Blocking:** the call does not return until the bot arrives or the route can no longer be followed (for example the bot left the world). Each step waits `walk_delay`.

```lua
getBot():findPath(x, y)
sleep(math.random(delayPaths, delayPaths + 20))
```

### 5.8 Collecting items

#### `bot:collect(range, interval_ms)`

Picks up dropped items near the bot.

| Parameter | Type | Required | Description |
| --- | --- | --- | --- |
| `range` | integer (`0`-`255`) | yes | Radius in **tiles**. Not limited to `1`-`5` (that limit only applies to `collect_range`). |
| `interval_ms` | uint | yes | Wait in ms after each pickup request. |

**Returns:** `integer`. The number of pickup requests sent (`0` if the bot is not in a world).

Behavior:
- Respects `ignore_gems`, `ignore_essences`, and `collect_path_check`.
- Skips items that no longer fit in the inventory (stack of 200, or no free slot). Gems always fit.
- Sends roughly 32 requests at most per call. Call it again for more.

```lua
getBot():collect(5, 100)
```

#### `bot:collectObject(oid, range)`

Picks up one specific dropped item.

| Parameter | Type | Required | Description |
| --- | --- | --- | --- |
| `oid` | uint | yes | Object ID (`NetObject.oid`). |
| `range` | number | yes | Maximum distance in **tiles**. |

**Returns:** nothing. Does nothing if the object does not exist or is farther than `range`.

### 5.9 Settings methods

Each method is equivalent to assigning the matching property.

| Method | Same as | Parameter |
| --- | --- | --- |
| `bot:setAutoCollect(enabled)` | `bot.auto_collect = enabled` | `enabled` (boolean) |
| `bot:setIgnoreGems(enabled)` | `bot.ignore_gems = enabled` | `enabled` (boolean) |
| `bot:setIgnoreEssences(enabled)` | `bot.ignore_essences = enabled` | `enabled` (boolean) |
| `bot:setAutoLeaveOnMod(enabled)` | `bot.auto_leave_on_mod = enabled` | `enabled` (boolean) |
| `bot:setAutoBan(enabled)` | `bot.auto_ban = enabled` | `enabled` (boolean) |

All return nothing.

### 5.10 Script control

#### `bot:stopScript()`

Currently has **no effect**. To end a script from inside, `return` from the top level of the script. See [Known limitations](#13-known-limitations).

---

## 6. World

Returned by `getWorld()` / `bot:getWorld()`. A snapshot: it does not change after you receive it.

### Properties

| Property | Type | Access | Description |
| --- | --- | --- | --- |
| `name` | string | R | World name. |
| `x` | integer | R | World width in tiles. |
| `y` | integer | R | World height in tiles. |
| `tile_count` | integer | R | Total number of tiles. |
| `version` | integer | R | World data version. |
| `tiles` | `Tile[]` | R | All tiles (read-only sequence). |
| `objects` | `NetObject[]` | R | All dropped objects (read-only sequence). |
| `players` | `Player[]` | R | All players (read-only sequence). |
| `npcs` | `NPC[]` | R | All NPCs (read-only sequence). |

### Methods

#### `world:getTile(x, y)`

| Parameter | Type | Required | Description |
| --- | --- | --- | --- |
| `x` | uint | yes | Tile X. |
| `y` | uint | yes | Tile Y. |

**Returns:** `Tile | nil`. `nil` if outside the world.

```lua
local tile = getTile(x, y)
if tile and tile:canHarvest() and tile.fg == seedId then ... end
```

#### `world:getTiles()`

**Returns:** `Tile[]` (read-only sequence).

#### `world:getObject(oid)`

| Parameter | Type | Required | Description |
| --- | --- | --- | --- |
| `oid` | uint | yes | Object ID. |

**Returns:** `NetObject | nil`.

#### `world:getObjects()`

**Returns:** `NetObject[]` (read-only sequence).

#### `world:getPlayer(key)`

| Parameter | Type | Required | Description |
| --- | --- | --- | --- |
| `key` | integer or string | yes | Net ID, or player name (case-insensitive). |

**Returns:** `Player | nil`.

#### `world:getPlayers()`

**Returns:** `Player[]` (read-only sequence).

#### `world:getLocal()`

**Returns:** `Player`. The bot's own player, filled the same way as `bot:getLocal()`.

#### `world:getNPC(id)`

| Parameter | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | integer (`0`-`255`) | yes | NPC ID. |

**Returns:** `NPC | nil`.

#### `world:getNPCs()`

**Returns:** `NPC[]` (read-only sequence).

#### `world:isValidPosition(x, y)`

| Parameter | Type | Required | Description |
| --- | --- | --- | --- |
| `x` | integer | yes | Tile X. Negative values return `false`. |
| `y` | integer | yes | Tile Y. Negative values return `false`. |

**Returns:** `boolean`. `true` when `0 <= x < world.x` and `0 <= y < world.y`.

#### `world:getTileParent(tile)`

| Parameter | Type | Required | Description |
| --- | --- | --- | --- |
| `tile` | `Tile` | yes | A tile that may be part of a larger block. |

**Returns:** `Tile | nil`. The main tile of a multi-tile block when `tile` has the `HAS_PARENT` flag, otherwise `nil`.

---

## 7. World entities

### 7.1 Player

Returned by `getLocal()`, `getPlayer()`, and `getPlayers()`. All properties are read only.

| Property | Type | Access | Description |
| --- | --- | --- | --- |
| `name` | string | R | Player name. |
| `country` | string | R | Country code. Empty for the bot's own player. |
| `netid` | integer | R | Network ID. |
| `userid` | integer | R | User ID. |
| `posx` | number | R | X position in **pixels**. |
| `posy` | number | R | Y position in **pixels**. |
| `avatarFlags` | integer | R | Avatar state flags. Always `0` for the bot's own player. |
| `roleicon` | string | R | Role/title icon. Empty for the bot's own player. |

```lua
local me = getLocal()
local tileX = math.floor(me.posx / 32)
local tileY = math.floor(me.posy / 32)
```

### 7.2 Tile

All properties are read only.

| Property | Type | Access | Description |
| --- | --- | --- | --- |
| `fg` / `foreground` | integer | R | Foreground item ID (`0` = empty). |
| `bg` / `background` | integer | R | Background item ID. |
| `x` | integer | R | Tile X. |
| `y` | integer | R | Tile Y. |
| `flags` | integer | R | Raw flag bitmask. See [Tile flags](#tile-flags). |
| `parent` | integer | R | Zero-based index of the parent tile. Only meaningful with the `HAS_PARENT` flag. Prefer `world:getTileParent(tile)`. |

#### `tile:hasExtra()`

**Returns:** `boolean`. `true` if the tile has extra data (sign text, lock info, seed state, and so on).

#### `tile:getExtra()`

**Returns:** `table | nil`. `nil` when there is no extra data. The `type` field tells you which fields exist. See [Tile extra data](#tile-extra-data).

```lua
local extra = tile:getExtra()
if extra and extra.type == "sign" then print(extra.label) end
```

#### `tile:canHarvest()`

**Returns:** `boolean`. `true` when the tile is a seed that currently has fruit on it (`item_on_tree > 0`). It does not compare growth time.

#### `tile:hasFlag(flag)`

| Parameter | Type | Required | Description |
| --- | --- | --- | --- |
| `flag` | integer (`0`-`65535`) | yes | Bit mask to test. |

**Returns:** `boolean`. `true` if any of the given bits are set.

### 7.3 NetObject

A dropped item. All properties are read only.

| Property | Type | Access | Description |
| --- | --- | --- | --- |
| `id` | integer | R | Item ID. |
| `x` | number | R | X position in **pixels**. |
| `y` | number | R | Y position in **pixels**. |
| `count` | integer | R | Item count. |
| `flags` | integer | R | Object flags. |
| `oid` | integer | R | Unique object ID. Use with `getObject` and `collectObject`. |

```lua
for _, object in ipairs(getObjects()) do
    if object.id == id then
        getBot():findPath(math.floor(object.x / 32), math.floor(object.y / 32))
        getBot():collect(5, 100)
    end
end
```

### 7.4 NPC

All properties are read only.

| Property | Type | Access | Description |
| --- | --- | --- | --- |
| `type` | integer | R | NPC type. |
| `id` | integer | R | NPC ID. |
| `x` | number | R | X position. |
| `y` | number | R | Y position. |
| `destx` | number | R | Destination X. |
| `desty` | number | R | Destination Y. |
| `var` | integer | R | Variant value. |
| `unk` | integer | R | Unidentified field. |

---

## 8. Inventory and items

### 8.1 Inventory

Snapshot returned by `getInventory()`.

| Property | Type | Access | Description |
| --- | --- | --- | --- |
| `itemcount` | integer | R | Number of distinct items held. |
| `slotcount` | integer | R | Total inventory slots. |
| `items` | `InventoryItem[]` | R | All items. Normal table; order is not guaranteed. |

#### `inventory:getItem(id)`

| Parameter | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | integer or numeric string | yes | Item ID (`0`-`65535`). |

**Returns:** `InventoryItem | nil`.

#### `inventory:getItems()`

**Returns:** `InventoryItem[]`. Same as the `items` property.

#### `inventory:findItem(id)`

| Parameter | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | integer | yes | Item ID (`0`-`65535`). |

**Returns:** `integer`. Amount held, `0` if none.

#### `inventory:getItemCount(id)`

Alias of `findItem`.

#### `inventory:canCollect(id)`

| Parameter | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | integer | yes | Item ID. |

**Returns:** `boolean`. `true` if the bot can pick up more of this item: always for gems (`112`); for held items when the amount is below `200`; for new items when a slot is free.

```lua
local inv = getInventory()
if inv:findItem(blockId) >= 200 then return end
```

### 8.2 InventoryItem

| Property | Type | Access | Description |
| --- | --- | --- | --- |
| `id` | integer | R | Item ID. |
| `count` | integer | R | Amount held. |
| `isActive` | boolean | R | `true` when the slot's flag is non-zero (for example equipped). |

### 8.3 ItemInfo

Item definition returned by `getInfo()` / `getInfos()`. All properties are read only.

| Property | Type | Access | Description |
| --- | --- | --- | --- |
| `id` | integer | R | Item ID. |
| `name` | string | R | Item name. |
| `action_type` | integer | R | Action type. |
| `collision_type` | integer | R | Collision type. |
| `clothing_type` | integer | R | Clothing slot type. |
| `rarity` | integer | R | Rarity. |
| `grow_time` | integer | R | Grow time in seconds. |
| `drop_chance` | integer | R | Drop chance. |
| `texture` | string | R | Texture file name. |
| `texture_hash` | integer | R | Texture file hash. |
| `texture_x` | integer | R | Sprite X offset. |
| `texture_y` | integer | R | Sprite Y offset. |
| `seed_color` | integer | R | Seed base color (BGRA). |
| `seed_overlay_color` | integer | R | Seed overlay color (BGRA). |
| `null_Item` | boolean | R | `true` if the item name contains "null". |
| `strength` | integer | R | Hits needed to break the block (`block health / 6`). |

### 8.4 Login

Returned by `bot:getLogin()`.

| Property | Type | Access | Description |
| --- | --- | --- | --- |
| `mac` | string | R | The bot's MAC address. Change it with `bot:setMac()`. |

---

## 9. Packets and variants

### 9.1 GameUpdatePacket

A low-level packet. Create one with `GameUpdatePacket.new()` (all fields start at `0`) or receive one in an `Event.gameupdate` handler. Send it with `bot:sendRaw(pkt)`.

| Property | Type | Access | Description |
| --- | --- | --- | --- |
| `type` | integer (`0`-`255`) | R/W | Packet type. |
| `object_type` | integer (`0`-`255`) | R/W | Object type field. |
| `count1` | integer (`0`-`255`) | R/W | Jump count field. |
| `count2` | integer (`0`-`255`) | R/W | Animation type field. |
| `netid` | uint | R/W | Net ID. |
| `item` | integer | R/W | Target net ID / item field. |
| `flags` | uint | R/W | Packet flag bitmask. |
| `float_var` | number | R/W | Float value. |
| `int_data` | uint | R/W | Integer data value. |
| `vec_x` / `pos_x` | number | R/W | Primary vector X (the two names are the same field). |
| `vec_y` / `pos_y` | number | R/W | Primary vector Y. |
| `vec2_x` / `pos2_x` | number | R/W | Secondary vector X. |
| `vec2_y` / `pos2_y` | number | R/W | Secondary vector Y. |
| `particle_rotation` | number | R/W | Particle rotation. |
| `int_x` | integer | R/W | Integer X. |
| `int_y` | integer | R/W | Integer Y. |

```lua
local pkt = GameUpdatePacket.new()
pkt.type = 0
pkt.vec_x = 1600
pkt.vec_y = 800
getBot():sendRaw(pkt)
```

### 9.2 VariantList

Received in `Event.variantlist` handlers. Has no properties.

#### `vl:get(index)`

| Parameter | Type | Required | Description |
| --- | --- | --- | --- |
| `index` | uint | yes | **Zero-based** position. |

**Returns:** `Variant | nil`.

#### `vl:print()`

**Returns:** `string`. Every variant as text, joined with `", "`.

### 9.3 Variant

One value inside a `VariantList`. Has no properties.

| Method | Returns | Description |
| --- | --- | --- |
| `variant:getType()` | integer | `1` float, `2` string, `3` vec2, `4` vec3, `5` unsigned int, `9` signed int, `0` unknown. |
| `variant:getString()` | string | Value as text. |
| `variant:getInt()` | integer | Value as a signed 32-bit integer. |
| `variant:getFloat()` | number | Float value. `0.0` if the variant is not a float. |
| `variant:getVector2()` | `{ x, y }` | 2D vector. |
| `variant:getVector3()` | `{ x, y, z }` | 3D vector. `0, 0, 0` if the variant is not a vec3. |
| `variant:print()` | string | Alias of `getString()`. |

---

## 10. HTTP

### 10.1 HttpClient

#### `HttpClient.new()`

**Returns:** `HttpClient` with method `GET`, empty URL, no body, no proxy.

#### Properties

| Property | Type | Access | Description |
| --- | --- | --- | --- |
| `url` | string | R/W | Request URL. |
| `method` | string | R/W | HTTP method. Converted to upper case when assigned. |
| `content` | string | R/W | Request body. Assigning `""` removes the body. Reads as `""` when there is none. |
| `headers` | table | R | The header table. You cannot replace it, but you can change it in place: `client.headers["Name"] = "value"`. |

#### `client:setMethod(method)`

| Parameter | Type | Required | Description |
| --- | --- | --- | --- |
| `method` | string | yes | For example `"POST"`. Converted to upper case. |

**Returns:** nothing.

#### `client:setProxy(ptype, address)`

| Parameter | Type | Required | Description |
| --- | --- | --- | --- |
| `ptype` | integer | yes | `Proxy.http`, `Proxy.socks4`, or `Proxy.socks5`. Any other value is treated as SOCKS5. |
| `address` | string | yes | `"host:port"`. If it already contains `://`, it is used as written. |

**Returns:** nothing.

#### `client:removeProxy()`

Clears the proxy. **Returns:** nothing.

#### `client:request()`

Sends the request and waits for the response. Total timeout is **10 seconds**.

**Returns:** `HttpResult`.

- Network failures do **not** raise an error. They return a result with `status = 0` and `error = 1`.
- HTTP error statuses (404, 500, ...) are normal results; check `status`.
- A Lua error is raised only for an invalid URL or header, or if the response body cannot be read.

```lua
local client = HttpClient.new()
client.url = "https://example.com/api"
client.headers["User-Agent"] = "ZyBee"
local result = client:request()
if result.error ~= 0 then
    print("Request failed: " .. result:getError())
else
    print(result.status, result.body)
end
```

### 10.2 HttpResult

| Property | Type | Access | Description |
| --- | --- | --- | --- |
| `body` | string | R | Response body (may contain binary data). |
| `status` | integer | R | HTTP status code. `0` when the connection failed. |
| `error` | integer | R | `0` on success, `1` on error. |

#### `result:getError()`

**Returns:** `string`. Error message when `error` is `1`, otherwise `""`.

### 10.3 Proxy

Constants for `setProxy`. Read only.

| Constant | Value |
| --- | --- |
| `Proxy.http` | `1` |
| `Proxy.socks4` | `2` |
| `Proxy.socks5` | `3` |

---

## 11. Webhook

Sends messages to a Discord webhook.

### 11.1 Webhook

#### `Webhook.new([url])`

| Parameter | Type | Required | Description |
| --- | --- | --- | --- |
| `url` | string | no | Webhook URL. |

**Returns:** `Webhook`.

#### Properties

| Property | Type | Access | Description |
| --- | --- | --- | --- |
| `url` | string | R/W | Webhook URL. |
| `content` | string | R/W | Message text. |
| `username` | string | R/W | Override the display name. |
| `avatar_url` | string | R/W | Override the avatar image URL. |
| `embed1` | `Embed` | R | First embed. You cannot replace it; set its fields instead. |
| `embed2` | `Embed` | R | Second embed. |

Empty fields are left out of the message.

#### `webhook:makeContent()`

**Returns:** `string`. The JSON payload that `send()` would post. Nothing is sent. Only embeds with `use = true` are included.

#### `webhook:send()`

Posts the message (10 second timeout). **Returns:** nothing. Network or HTTP errors are **not reported**, so a failed send looks the same as a successful one.

#### `webhook:edit(message_id)`

Edits an existing message sent by this webhook.

| Parameter | Type | Required | Description |
| --- | --- | --- | --- |
| `message_id` | integer | yes | Discord message ID. |

**Returns:** nothing. Errors are not reported.

### 11.2 Embed

Accessed through `webhook.embed1` and `webhook.embed2`.

| Property | Type | Access | Description |
| --- | --- | --- | --- |
| `use` | boolean | R/W | Include this embed in the message. Default `false`. |
| `color` | uint | R/W | Embed color as an integer, for example `0x00FF00`. `0` means no color is sent. |
| `title` | string | R/W | Title. |
| `type` | string | R/W | Embed type. Default `"rich"`. This value is **not** included in the message. |
| `description` | string | R/W | Description text. |
| `url` | string | R/W | Link on the title. |
| `thumbnail` | string | R/W | Thumbnail image URL. |
| `image` | string | R/W | Main image URL. |
| `footer` | table | R | Table with optional `text` and `icon_url`. You cannot replace it; set fields: `embed.footer.text = "..."`. Sent when `text` or `icon_url` is set. |
| `author` | table | R | Table with optional `name`, `url`, `icon_url`. Set fields: `embed.author.name = "..."`. Sent **only when `name` is set**. |

#### `embed:addField(name, value, inline)`

Appends a field.

| Parameter | Type | Required | Description |
| --- | --- | --- | --- |
| `name` | string | yes | Field title. |
| `value` | string | yes | Field text. |
| `inline` | boolean | yes | Show side by side with other inline fields. |

**Returns:** nothing.

```lua
local wh = Webhook.new("https://discord.com/api/webhooks/...")
wh.content = "Hello from ZyBee!"
wh.embed1.use = true
wh.embed1.title = "Status"
wh.embed1.description = "Bot is running in " .. getWorld().name
wh.embed1.color = 0x00FF00
wh.embed1.footer.text = getUsername()
wh.embed1:addField("World", getWorld().name, true)
wh:send()
```

---

## 12. Reference tables

### Status values

Possible values of `bot.status`.

| Value | Meaning |
| --- | --- |
| `connecting` | Initial state; connecting. |
| `connected` | Connected to the game server. |
| `in_game` | In game: world select screen or inside a world. |
| `two_factor_auth` | Blocked by 2FA. Retries after the configured 2FA delay. |
| `server_overloaded` | Server overloaded. Retries after the configured delay. |
| `too_many_logins` | Too many concurrent logins. Retries after the configured delay. |
| `update_required` | A client update is required. The bot stops permanently. |
| `maintenance` | Server under maintenance. Retries after the configured delay. |
| `waiting_google_login` | Waiting for the user to finish Google login in the browser. |
| `waiting_growid` | Setting up the GrowID for a new Google account. |
| `disconnected` | Disconnected, no reconnect pending. |
| `account_suspend` | Account suspended or banned. The bot stops permanently. |
| `logon_fail` | Logon failed without a specific reason. The bot fetches a new token. |
| `http_block` | HTTP login blocked (403/443/429). Retries every 30 seconds. |
| `token_expired` | Login token expired. The bot stops; add it again with a fresh login. |
| `credential_invalid` | Wrong GrowID or password. The bot stops. |

### Tile flags

Bits in `Tile.flags`; test them with `tile:hasFlag(mask)`.

| Mask | Name | Meaning |
| --- | --- | --- |
| `0x0001` | `HAS_EXTRA_DATA` | Tile has extra data (`getExtra()` returns a table). |
| `0x0002` | `HAS_PARENT` | Tile belongs to a larger block (`getTileParent` works). |
| `0x0004` | `WAS_SPLICED` | Seed was spliced. |
| `0x0020` | `FLIPPED_X` | Tile is flipped horizontally. |
| `0x0040` | `IS_ON` | Tile is switched on. |
| `0x0080` | `IS_OPEN_TO_PUBLIC` | Tile (for example a lock) is open to the public. |
| `0x0100` | `BG_IS_ON` | Background is switched on. |
| `0x0200` | `FG_ALT_MODE` | Foreground is in its alternate mode. |

### Tile extra data

Fields returned by `tile:getExtra()`, by `type`.

| `type` | Fields |
| --- | --- |
| `"sign"` | `label` (string) |
| `"door"` | `label` (string), `flags` (integer) |
| `"lock"` | `settings` (integer), `owner_uid` (integer), `access_count` (integer) |
| `"seed"` | `time_passed` (integer), `item_on_tree` (integer) |
| `"mannequin"` | `label` (string), `hat`, `shirt`, `pants`, `boots`, `face`, `hand`, `back`, `hair`, `neck` (item IDs) |
| `"weather_machine"` | `settings` (integer) |
| `"dice"` | `symbol` (integer) |
| `"unknown"` | none |

---

## 13. Known limitations

These behave differently from what you might expect. Plan scripts around them.

| Item | Current behavior | Workaround |
| --- | --- | --- |
| `bot:stopScript()` | Does nothing. | `return` from the top level of the script. The user can still stop the script from the app. |
| `hasAccess(x, y)` and `world:hasAccess(x, y)` | `world:hasAccess` is not available, so the global `hasAccess` raises an error when the bot is in a world. | No full replacement. To check ownership only, compare a lock tile's `getExtra().owner_uid` with `getLocal().userid`. |
| `bot:getCaptcha()` | Always returns `nil`. | None. |
| `print(a, b)` | Only `a` is printed. | Concatenate: `print(a .. " " .. b)`. |
| `bot:findPath()` | Blocks until arrival. Cannot be cancelled from the script. | Use short paths; check `bot.status` before calling. |
| `bot:sendPacket(ptype, ...)` | Only types `2` and `3` are handled. | Use `bot:sendRaw()` for other packets. |
| Event handlers | Errors inside handlers are discarded. | Wrap handler bodies in `pcall`. |
| `webhook:send()` / `edit()` | Delivery failures are not reported. | Verify with `makeContent()`, or send through `HttpClient` to read the status. |
| `Embed.type` | Stored but never sent. | None needed; Discord defaults to rich embeds. |
| Read-only sequences | `table.sort`, `table.unpack`, `next` do not work on them. | Copy into a normal table with a loop. |
| `bot:getLocal()` / `world:getLocal()` | `country`, `roleicon`, `avatarFlags` are empty or `0`. | Use `getPlayer(name)` for another player's full data. |
