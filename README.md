# ZyBee Lua API

Dokumentasi API Lua untuk runtime ZyBee, disusun dari source Rust dan dicocokkan dengan `LUA.md`. Script berjalan di Lua 5.5, satu thread per bot.

Tanda **⚠️** berarti perilaku sebenarnya berbeda dari yang tertulis di `LUA.md`.

## Mulai cepat

```lua
local bot = getBot()

if not bot:isInWorld() then
    bot:warp("START")
    sleep(3000)
end

local world = getWorld()
print("World: " .. world.name)
print("Gem: " .. bot.gem_count)

local dirt = getInventory():getItem(2)
if dirt then print("Dirt: " .. dirt.count) end
```

Method dipanggil dengan titik dua (`bot:say("hai")`), properti dengan titik (`bot.auto_collect = false`).

### Aturan umum

- Properti ditandai **R** (baca saja) atau **R/W** (baca dan tulis).
- Koordinat `x, y` adalah **tile**, kecuali tertulis pixel. `Player.posx/posy` dan `NetObject.x/y` adalah **pixel** (bagi 32 untuk tile).
- Waktu dalam milidetik kecuali tertulis lain.
- Pencarian yang tidak menemukan apa pun mengembalikan `nil`.
- Semua panggilan ke bot bersifat sinkron: script menunggu sampai bot selesai (termasuk jeda `walk_delay` / `place_delay`).
- Library Lua yang aktif: dasar, `table`, `string`, `math`, `io`. Tidak ada `os`, `require`, `coroutine`, `utf8`.
- `World.tiles`, `World.objects`, `World.players`, `World.npcs`, serta `getTiles()`, `getObjects()`, `getPlayers()`, `getNPCs()` mengembalikan *lazy sequence*: bisa dipakai dengan `#t`, `t[i]`, `pairs`, `ipairs`, tetapi **bukan** dengan `table.sort`, `table.unpack`, atau `next`. Salin ke table biasa jika perlu.

## Fungsi global

### Script dan file

| Fungsi | Return | Keterangan |
| --- | --- | --- |
| `sleep(ms)` | `nil` | Menjeda script. Langsung berhenti jika script distop. |
| `print(value)` | `nil` | Mencetak ke log bot. ⚠️ Hanya argumen pertama yang dipakai; string/number/boolean saja (tipe lain tercetak `[Tipe data tidak bisa di-print]`). |
| `read(path)` | `string` | Membaca seluruh file. Error jika file tidak ada. |
| `write(path, content)` | `nil` | Menimpa file. |
| `append(path, content)` | `nil` | Menambah isi file (dibuat jika belum ada). |
| `removeColor(text)` | `string` | Menghapus kode warna `` `X `` (backtick + 1 karakter). |
| `clearConsole()` | `nil` | Mengosongkan console bot. |
| `getUsername()` | `string` | GrowID bot. |

`read`, `write`, `append` tidak dibatasi ke folder tertentu.

### Bot dan world (shortcut)

| Fungsi | Return | Keterangan |
| --- | --- | --- |
| `getBot()` | `Bot` | Bot milik script ini. |
| `getLocal()` | `Player` | Sama dengan `getBot():getLocal()`. |
| `getWorld()` | `World` atau `nil` | Snapshot world. `nil` jika tidak di world. |
| `getInventory()` | `Inventory` | Salinan inventory. |
| `buy(pack_id)` | `nil` | Sama dengan `getBot():buy(pack_id)`. |
| `getPlayer(key)` | `Player` atau `nil` | `key` = net ID (number) atau nama (string, tidak peka huruf). |
| `getPlayers()` | `Player[]` | Semua pemain. `{}` jika tidak di world. |
| `getTile(x, y)` | `Tile` atau `nil` | Tile pada koordinat. |
| `getTiles()` | `Tile[]` | Semua tile. |
| `getObject(oid)` | `NetObject` atau `nil` | Objek jatuh berdasarkan `oid`. |
| `getObjects()` | `NetObject[]` | Semua objek jatuh. |
| `getNPC(id)` | `NPC` atau `nil` | NPC berdasarkan ID (0-255). |
| `getNPCs()` | `NPC[]` | Semua NPC. |
| `hasAccess(x, y)` | `boolean` | ⚠️ **Rusak**: memanggil `World:hasAccess` yang tidak ada di source, sehingga error saat di dalam world. |

### Katalog item

| Fungsi | Return | Keterangan |
| --- | --- | --- |
| `getInfo(id)` | `ItemInfo` atau `nil` | Cari item dari ID. |
| `getInfo(name)` | `ItemInfo` atau `nil` | Cari dari nama (string angka dianggap ID). |
| `getInfos()` | `ItemInfo[]` | Semua item dari `items.dat`. |

```lua
local info = getInfo(7188)
print("Hits to break: " .. info.strength)
```

### Store pack

| Variabel | Tipe | Keterangan |
| --- | --- | --- |
| `packs` | `string` | Teks mentah, format `Name:PackID:Gems:Items`. |
| `PackDB` | `table` | Entri pack berdasarkan `pack_id`. |
| `PackNames` | `table` | Entri yang sama berdasarkan nama tampilan. |

Isi tiap entri: `name`, `pack_id`, `gems` (number), `items` (table), `items_raw` (string).

```lua
local p = PackDB["small_lock"]
print(p.name, p.gems)
```

### Variabel dari Executor

`BOT_INDEX`, `BOT_COUNT`, `BOT_ID` disuntikkan oleh tab Executor. `BOT_INDEX` adalah urutan bot (1, 2, 3, ...) di antara bot yang dikirimi script, `BOT_COUNT` jumlah bot penerima, `BOT_ID` id internal bot. Tidak ada jika script dijalankan dari tempat lain.

```lua
bot:warp(worlds[BOT_INDEX] or worlds[1])
```

`pairs` dan `ipairs` dibungkus agar lazy sequence bisa diiterasi; untuk table biasa perilakunya sama.

## Event

Handler hanya dijalankan di dalam `listenEvents()`. Satu handler per tipe event. ⚠️ Error di dalam handler ditelan tanpa log; gunakan `pcall` jika ingin melihatnya.

| Konstanta | Nilai | Handler |
| --- | --- | --- |
| `Event.variantlist` | 1 | `fn(vl: VariantList, net_id: number)` |
| `Event.gameupdate` | 2 | `fn(pkt: GameUpdatePacket)` |
| `Event.gamemessage` | 3 | `fn(text: string)` |

| Fungsi | Return | Keterangan |
| --- | --- | --- |
| `addEvent(etype, fn)` | `nil` | Mendaftarkan handler (menimpa yang lama). |
| `removeEvent(etype)` | `nil` | Menghapus handler satu tipe. |
| `removeEvents()` | `nil` | Menghapus semua handler. |
| `listenEvents([secs])` | `nil` | Memblokir dan mengirim event ke handler. Tanpa `secs` = tanpa batas. Kembali saat waktu habis, `unlistenEvents()` dipanggil, atau script distop. |
| `unlistenEvents()` | `nil` | Membuat `listenEvents()` keluar. |

```lua
addEvent(Event.variantlist, function(vl, net_id)
    if vl:get(0):getString() == "OnConsoleMessage" then
        print(vl:get(1):getString())
    end
end)
listenEvents(30)
```

## Objek `Bot`

### Properti

| Properti | Akses | Keterangan |
| --- | --- | --- |
| `name` | R | GrowID bot. |
| `status` | R | String status (lihat [Status](#status)). |
| `gem_count` | R | Jumlah gem. |
| `auto_collect` | R/W | Ambil item otomatis. |
| `ignore_gems` | R/W | Lewati gem (ID 112) saat collect. |
| `ignore_essences` | R/W | Lewati essence (5024/5026/5028/5030) saat collect. |
| `auto_leave_on_mod` | R/W | Keluar world saat moderator muncul. |
| `auto_ban` | R/W | Kirim `/ban <nama>` saat pemain non-lokal muncul. |
| `collect_interval` | R/W | Interval auto-collect (ms). Default 500. |
| `collect_range` | R/W | Radius auto-collect (tile), dibatasi 1-5. Default 3. |
| `collect_path_check` | R/W | Lewati objek yang tidak punya path A*. |
| `reconnect_interval` | R/W | Jeda sebelum reconnect (ms). Default 5000, `0` = langsung. |
| `place_delay` | R/W | Jeda antar place/punch (ms). |
| `walk_delay` | R/W | Jeda antar langkah (ms). |

### Info dan status

| Method | Return | Keterangan |
| --- | --- | --- |
| `bot:getWorld()` | `World` atau `nil` | Snapshot world. |
| `bot:getInventory()` | `Inventory` | Salinan inventory. |
| `bot:getLogin()` | `Login` | Info login (`mac`). |
| `bot:getLocal()` | `Player` | Pemain lokal. ⚠️ Hanya `name`, `netid`, `userid`, `posx`, `posy` terisi; `country` dan `roleicon` kosong, `avatarFlags` selalu 0. |
| `bot:getPing()` | `number` | Ping (ms). |
| `bot:getCaptcha()` | `nil` | Stub, selalu `nil`. |
| `bot:isInWorld([name])` | `boolean` | Apakah di world. Dengan `name`, cocokkan nama world (tidak peka huruf). |
| `bot:isInTile(x, y)` | `boolean` | Apakah bot tepat di tile itu. |
| `bot:getPath(x, y)` | `{x, y}[]` | Path A* tanpa bergerak. Kosong jika tidak ada path. |

### Jaringan

| Method | Return | Keterangan |
| --- | --- | --- |
| `bot:connect()` | `true` | Reconnect manual (mengabaikan auto-reconnect). |
| `bot:disconnect()` | `nil` | Memutus koneksi. |
| `bot:sendRaw(pkt)` | `nil` | Mengirim `GameUpdatePacket` mentah. |
| `bot:sendPacket(type, text)` | `nil` | ⚠️ Hanya `type` 2 (teks) dan 3 (game message) yang diproses; tipe lain diabaikan tanpa error. |
| `bot:setMac(mac)` | `nil` | Mengubah MAC. |

### Aksi world

| Method | Return | Keterangan |
| --- | --- | --- |
| `bot:warp(name[, id])` | `nil` | Warp ke world; `id` = ID pintu (default `""`). |
| `bot:say(text)` | `nil` | Kirim chat atau command. |
| `bot:leaveWorld()` | `nil` | Keluar world. |
| `bot:respawn()` | `nil` | Respawn. |
| `bot:active(x, y)` | `nil` | Aktifkan tile (mis. pintu). |
| `bot:enter()` | `nil` | Aktifkan tile tempat bot berdiri. |
| `bot:enter(pass)` | `nil` | ⚠️ Mengirim `pass` sebagai input teks (bukan memanggil pintu). |

### Aksi tile

| Method | Return | Keterangan |
| --- | --- | --- |
| `bot:place(x, y, item_id)` | `nil` | Letakkan item di tile absolut. Jika item tidak ada di inventory hanya dicatat di log (tanpa error). |
| `bot:hit(x, y)` | `nil` | Pukul tile. |
| `bot:wrench(x, y)` | `nil` | Wrench tile. |
| `bot:wrenchPlayer(net_id)` | `nil` | Wrench pemain. |

```lua
getBot():place(targetX, targetY, blockID)
sleep(math.random(delayPlace, delayPlace + 50))
getBot():hit(targetX, targetY)
```

### Inventory

| Method | Return | Keterangan |
| --- | --- | --- |
| `bot:wear(item_id)` | `nil` | Pakai item. |
| `bot:unwear(item_id)` | `nil` | Lepas item. |
| `bot:use(item_id)` | `nil` | Alias `wear`. |
| `bot:drop(item_id, count)` | `nil` | Jatuhkan item. |
| `bot:trash(item_id, count)` | `nil` | Buang item permanen. |
| `bot:fastDrop(item_id, count)` | `nil` | Drop langsung lewat `dialog_return`. |
| `bot:fastTrash(item_id, count)` | `nil` | Trash langsung lewat `dialog_return`. |
| `bot:buy(pack_id)` | `nil` | Beli pack store, mis. `small_lock`. |

```lua
getBot():drop(blockId, getInventory():findItem(blockId))
```

### Gerak dan collect

Perpindahan dilakukan langsung ke tile tujuan (tanpa cek tabrakan), lalu bot menunggu `walk_delay`. Tujuan berkoordinat negatif diabaikan.

| Method | Return | Keterangan |
| --- | --- | --- |
| `bot:moveTo(dx, dy)` | `nil` | Pindah relatif (offset tile). |
| `bot:moveTile(x, y)` | `nil` | Pindah ke tile absolut. |
| `bot:moveLeft([n])` | `nil` | Kiri `n` tile (default 1). |
| `bot:moveRight([n])` | `nil` | Kanan `n` tile. |
| `bot:moveUp([n])` | `nil` | Atas `n` tile. |
| `bot:moveDown([n])` | `nil` | Bawah `n` tile. |
| `bot:setDirection(left)` | `nil` | Hadap kiri jika `true`. |
| `bot:findPath(x, y)` | `nil` | ⚠️ **Memblokir** sampai tiba (bukan non-blocking). |
| `bot:collect(range, interval_ms)` | `number` | ⚠️ `range` dalam **tile**, bukan pixel. `interval_ms` = jeda setelah tiap paket pickup. Return = jumlah paket pickup terkirim. Menghormati `ignore_gems`, `ignore_essences`, `collect_path_check`; melewati item yang stack-nya penuh (≥ 200). |
| `bot:collectObject(oid, range)` | `nil` | ⚠️ `range` dalam **tile**. Tidak berbuat apa-apa jika objek tidak ada atau terlalu jauh. |

```lua
getBot():findPath(x, y)
sleep(math.random(delayPaths, delayPaths + 20))
getBot():collect(5, 100)
```

### Pengaturan

| Method | Return | Keterangan |
| --- | --- | --- |
| `bot:setAutoCollect(on)` | `nil` | Sama dengan `bot.auto_collect = on`. |
| `bot:setIgnoreGems(on)` | `nil` | Sama dengan `bot.ignore_gems = on`. |
| `bot:setIgnoreEssences(on)` | `nil` | Sama dengan `bot.ignore_essences = on`. |
| `bot:setAutoLeaveOnMod(on)` | `nil` | Sama dengan `bot.auto_leave_on_mod = on`. |
| `bot:setAutoBan(on)` | `nil` | Sama dengan `bot.auto_ban = on`. |
| `bot:stopScript()` | `nil` | ⚠️ **Tidak melakukan apa-apa** saat ini. Untuk berhenti, gunakan `return` di level atas. |

### Status

| Nilai `bot.status` | Keterangan |
| --- | --- |
| `connecting` | Mencoba konek. |
| `connected` | Terhubung ke server. |
| `in_game` | Di layar pilih world atau di dalam world. |
| `two_factor_auth` | Terblokir 2FA, retry setelah `twofa_secs`. |
| `server_overloaded` | Server penuh, retry setelah `server_overload_secs`. |
| `too_many_logins` | Terlalu banyak login, retry setelah `too_many_logins_secs`. |
| `update_required` | Perlu update klien; bot berhenti permanen. |
| `maintenance` | Maintenance, retry setelah `maintenance_secs`. |
| `waiting_google_login` | Menunggu login Google di browser. |
| `waiting_growid` | Menyiapkan GrowID akun Google baru. |
| `disconnected` | Terputus, tanpa auto-reconnect. |
| `account_suspend` | Akun disuspend/ban; bot berhenti permanen. |
| `logon_fail` | Logon gagal tanpa alasan khusus; bot ambil token ulang. |
| `http_block` | Login HTTP diblok (403/443/429); retry tiap 30 detik. |
| `token_expired` | Token kedaluwarsa; bot berhenti, tambahkan ulang. |
| `credential_invalid` | GrowID/password salah; bot berhenti. |

## Objek `World`

Snapshot saat `getWorld()` dipanggil; isinya tidak ikut berubah.

| Properti | Tipe | Keterangan |
| --- | --- | --- |
| `name` | `string` | Nama world. |
| `x` | `number` | Lebar (tile). |
| `y` | `number` | Tinggi (tile). |
| `tile_count` | `number` | Jumlah tile. |
| `version` | `number` | Versi data world. |
| `tiles` | `Tile[]` | Semua tile. |
| `objects` | `NetObject[]` | Semua objek jatuh. |
| `players` | `Player[]` | Semua pemain. |
| `npcs` | `NPC[]` | Semua NPC. |

| Method | Return | Keterangan |
| --- | --- | --- |
| `world:getTile(x, y)` | `Tile` atau `nil` | Tile pada koordinat. |
| `world:getTiles()` | `Tile[]` | Semua tile. |
| `world:getObject(oid)` | `NetObject` atau `nil` | Objek berdasarkan `oid`. |
| `world:getObjects()` | `NetObject[]` | Semua objek. |
| `world:getPlayer(key)` | `Player` atau `nil` | Net ID atau nama (tidak peka huruf). |
| `world:getPlayers()` | `Player[]` | Semua pemain. |
| `world:getLocal()` | `Player` | Pemain lokal (field terisi sama seperti `bot:getLocal()`). |
| `world:getNPC(id)` | `NPC` atau `nil` | NPC berdasarkan ID. |
| `world:getNPCs()` | `NPC[]` | Semua NPC. |
| `world:isValidPosition(x, y)` | `boolean` | `true` jika di dalam batas world. |
| `world:getTileParent(tile)` | `Tile` atau `nil` | Tile induk bila `tile` punya flag `HAS_PARENT`. |
| `world:hasAccess(x, y)` | - | ⚠️ Ada di `LUA.md` tetapi **tidak ada** di source. |

## Objek `Player`

| Properti | Akses | Keterangan |
| --- | --- | --- |
| `name` | R | Nama. |
| `country` | R | Kode negara (kosong untuk pemain lokal). |
| `netid` | R | Net ID. |
| `userid` | R | User ID. |
| `posx` | R | X dalam **pixel**. ⚠️ `LUA.md` menulis tile. |
| `posy` | R | Y dalam **pixel**. |
| `avatarFlags` | R | State flags (`mstate`); 0 untuk pemain lokal. |
| `roleicon` | R | Ikon role (kosong untuk pemain lokal). |

```lua
local me = getLocal()
local x = math.floor(me.posx / 32)
local y = math.floor(me.posy / 32)
```

## Objek `Tile`

| Properti | Akses | Keterangan |
| --- | --- | --- |
| `fg` / `foreground` | R | ID item foreground. |
| `bg` / `background` | R | ID item background. |
| `x`, `y` | R | Posisi tile. |
| `flags` | R | Bitmask flag mentah. |
| `parent` | R | Indeks tile induk (bermakna bila `HAS_PARENT`). |

| Method | Return | Keterangan |
| --- | --- | --- |
| `tile:hasExtra()` | `boolean` | Apakah punya data tambahan. |
| `tile:getExtra()` | `table` atau `nil` | Data tambahan; field `type` menentukan isinya (tabel di bawah). |
| `tile:canHarvest()` | `boolean` | ⚠️ `true` jika tile adalah seed **dan** `item_on_tree > 0`. Tidak membandingkan waktu tumbuh. |
| `tile:hasFlag(flag)` | `boolean` | Apakah bit flag aktif. |

```lua
local t = getTile(px, y)
if t and t:canHarvest() and t.fg == seedId then
    getBot():hit(px, y)
end
```

### `getExtra()`

| `type` | Field tambahan |
| --- | --- |
| `"sign"` | `label` |
| `"door"` | `label`, `flags` |
| `"lock"` | `settings`, `owner_uid`, `access_count` |
| `"seed"` | `time_passed`, `item_on_tree` |
| `"mannequin"` | `label`, `hat`, `shirt`, `pants`, `boots`, `face`, `hand`, `back`, `hair`, `neck` |
| `"weather_machine"` | `settings` |
| `"dice"` | `symbol` |
| `"unknown"` | - |

### Flag tile

| Nilai | Nama |
| --- | --- |
| `0x0001` | `HAS_EXTRA_DATA` |
| `0x0002` | `HAS_PARENT` |
| `0x0004` | `WAS_SPLICED` |
| `0x0020` | `FLIPPED_X` |
| `0x0040` | `IS_ON` |
| `0x0080` | `IS_OPEN_TO_PUBLIC` |
| `0x0100` | `BG_IS_ON` (⚠️ belum ada di `LUA.md`) |
| `0x0200` | `FG_ALT_MODE` |

## Objek `NetObject`

Item yang jatuh di world.

| Properti | Akses | Keterangan |
| --- | --- | --- |
| `id` | R | ID item. |
| `x`, `y` | R | Posisi dalam pixel. |
| `count` | R | Jumlah. |
| `flags` | R | Flag objek. |
| `oid` | R | ID unik objek. |

```lua
for _, object in ipairs(getObjects()) do
    if object.id == id then
        getBot():findPath(math.floor(object.x / 32), math.floor(object.y / 32))
        getBot():collect(5, 100)
    end
end
```

## Objek `NPC`

| Properti | Akses | Keterangan |
| --- | --- | --- |
| `type` | R | Tipe NPC. |
| `id` | R | ID NPC. |
| `x`, `y` | R | Posisi. |
| `destx`, `desty` | R | Tujuan. |
| `var` | R | Nilai varian. |
| `unk` | R | Field tak dikenal. |

## Objek `Inventory`

Mengembalikan salinan; tidak ikut berubah setelah diambil.

| Properti | Akses | Keterangan |
| --- | --- | --- |
| `itemcount` | R | Jumlah jenis item. |
| `slotcount` | R | Total slot. |
| `items` | R | `InventoryItem[]` (urutan tidak dijamin). |

| Method | Return | Keterangan |
| --- | --- | --- |
| `inv:getItem(id)` | `InventoryItem` atau `nil` | Item berdasarkan ID. |
| `inv:getItems()` | `InventoryItem[]` | Semua item. |
| `inv:findItem(id)` | `number` | Jumlah item, `0` jika tidak punya. |
| `inv:getItemCount(id)` | `number` | Alias `findItem`. |
| `inv:canCollect(id)` | `boolean` | `true` jika masih muat. Gem selalu `true`; item yang ada harus < 200; item baru butuh slot kosong. |

### `InventoryItem`

| Properti | Akses | Keterangan |
| --- | --- | --- |
| `id` | R | ID item. |
| `count` | R | Jumlah. |
| `isActive` | R | `true` jika flag slot tidak nol. |

## Objek `ItemInfo`

Dari `getInfo()` dan `getInfos()`.

| Properti | Tipe | Keterangan |
| --- | --- | --- |
| `id` | `number` | ID item. |
| `name` | `string` | Nama. |
| `action_type` | `number` | Tipe aksi. |
| `collision_type` | `number` | Tipe tabrakan. |
| `clothing_type` | `number` | Slot pakaian. |
| `rarity` | `number` | Rarity. |
| `grow_time` | `number` | Waktu tumbuh (detik). |
| `drop_chance` | `number` | Drop chance. |
| `texture` | `string` | Nama file tekstur. |
| `texture_hash` | `number` | Hash tekstur. |
| `texture_x`, `texture_y` | `number` | Offset sprite. |
| `seed_color` | `number` | Warna dasar seed (BGRA). |
| `seed_overlay_color` | `number` | Warna overlay seed (BGRA). |
| `null_Item` | `boolean` | `true` jika nama mengandung "null". |
| `strength` | `number` | Jumlah pukulan (`block_health / 6`). |

## Objek `Login`

| Properti | Akses | Keterangan |
| --- | --- | --- |
| `mac` | R | MAC address bot. |

## `GameUpdatePacket`

Dibuat dengan `GameUpdatePacket.new()` (semua field 0). Semua properti **R/W**.

| Properti | Tipe | Keterangan |
| --- | --- | --- |
| `type` | u8 | Tipe paket. |
| `object_type` | u8 | Object type. |
| `count1` | u8 | Jump count. |
| `count2` | u8 | Animation type. |
| `netid` | u32 | Net ID. |
| `item` | i32 | Target net ID / item. |
| `flags` | u32 | Bitmask flag. |
| `float_var` | f32 | Float variable. |
| `int_data` | u32 | Nilai integer. |
| `vec_x` / `pos_x`, `vec_y` / `pos_y` | f32 | Vektor utama. |
| `vec2_x` / `pos2_x`, `vec2_y` / `pos2_y` | f32 | Vektor kedua. |
| `particle_rotation` | f32 | Rotasi partikel. |
| `int_x`, `int_y` | i32 | Integer X/Y. |

```lua
local pkt = GameUpdatePacket.new()
getBot():sendRaw(pkt)
```

## `VariantList` dan `Variant`

Diterima di handler `Event.variantlist`.

| Method | Return | Keterangan |
| --- | --- | --- |
| `vl:get(index)` | `Variant` atau `nil` | Variant pada indeks (mulai dari **0**). |
| `vl:print()` | `string` | Semua variant digabung dengan `", "`. |
| `v:getType()` | `number` | 1=float, 2=string, 3=vec2, 4=vec3, 5=uint, 9=int, 0=tak dikenal. |
| `v:getString()` | `string` | Nilai sebagai string. |
| `v:getInt()` | `number` | Nilai sebagai integer bertanda 32-bit. |
| `v:getFloat()` | `number` | Nilai float; `0.0` jika bukan float. |
| `v:getVector2()` | `{x, y}` | Vektor 2D. |
| `v:getVector3()` | `{x, y, z}` | Vektor 3D (`0,0,0` jika bukan vec3). |
| `v:print()` | `string` | Alias `getString()`. |

## `HttpClient`

```lua
local c = HttpClient.new()
c.url = "https://example.com"
c.headers["User-Agent"] = "ZyBee"
local r = c:request()
if r.error ~= 0 then print(r:getError()) else print(r.status, r.body) end
```

| Properti | Akses | Keterangan |
| --- | --- | --- |
| `url` | R/W | URL request. |
| `method` | R/W | Metode HTTP (otomatis huruf besar). Default `GET`. |
| `content` | R/W | Body. String kosong = tanpa body. |
| `headers` | R | Table header; ubah langsung (`c.headers["X"] = "y"`). |

| Method | Return | Keterangan |
| --- | --- | --- |
| `HttpClient.new()` | `HttpClient` | Membuat client baru. |
| `c:setMethod(method)` | `nil` | Mengatur metode. |
| `c:setProxy(type, address)` | `nil` | `type` = `Proxy.http` / `Proxy.socks4` / `Proxy.socks5`; `address` = `"host:port"` (jika sudah ada `://`, dipakai apa adanya). |
| `c:removeProxy()` | `nil` | Menghapus proxy. |
| `c:request()` | `HttpResult` | Mengirim request. Memblokir, timeout total 10 detik. Gagal jaringan tidak melempar error: `status = 0`, `error = 1`. |

| `HttpResult` | Keterangan |
| --- | --- |
| `r.body` | Isi respons (string). |
| `r.status` | Kode HTTP, `0` jika gagal koneksi. |
| `r.error` | `0` sukses, `1` error. |
| `r:getError()` | Pesan error (string). |

`Proxy.http` = 1, `Proxy.socks4` = 2, `Proxy.socks5` = 3.

## `Webhook` (Discord)

```lua
local wh = Webhook.new("https://discord.com/api/webhooks/...")
wh.content = "Hello from ZyBee!"
wh.embed1.use = true
wh.embed1.title = "Status"
wh.embed1.description = "Bot is running in " .. getWorld().name
wh.embed1.color = 0x00FF00
wh.embed1:addField("World", getWorld().name, true)
wh:send()
```

| Properti | Akses | Keterangan |
| --- | --- | --- |
| `url` | R/W | URL webhook. |
| `content` | R/W | Teks pesan. |
| `username` | R/W | Nama tampilan pengganti. |
| `avatar_url` | R/W | Avatar pengganti. |
| `embed1`, `embed2` | R | Objek `Embed`. |

| Method | Return | Keterangan |
| --- | --- | --- |
| `Webhook.new([url])` | `Webhook` | Membuat webhook. |
| `wh:makeContent()` | `string` | JSON payload tanpa mengirim. |
| `wh:send()` | `nil` | POST payload. ⚠️ Kegagalan jaringan ditelan tanpa pesan. |
| `wh:edit(message_id)` | `nil` | Edit pesan (PATCH ke `{url}/messages/{id}`). Kegagalan juga diabaikan. |

### `Embed`

| Properti | Akses | Keterangan |
| --- | --- | --- |
| `use` | R/W | Sertakan embed (default `false`). |
| `color` | R/W | Warna integer (`0` = tidak dikirim). |
| `title` | R/W | Judul. |
| `type` | R/W | Default `"rich"`. ⚠️ Tidak ikut dikirim di payload. |
| `description` | R/W | Deskripsi. |
| `url` | R/W | URL pada judul. |
| `thumbnail` | R/W | URL thumbnail. |
| `image` | R/W | URL gambar utama. |
| `footer` | R/W | Table `{ text?, icon_url? }`. |
| `author` | R/W | Table `{ name?, url?, icon_url? }`. Hanya dikirim jika `name` terisi. |

| Method | Return | Keterangan |
| --- | --- | --- |
| `embed:addField(name, value, inline)` | `nil` | Menambah field. Ketiga argumen wajib. |

---

## Lampiran: hasil audit terhadap `LUA.md`

**A. Cocok dan jelas (tidak perlu diubah):** semua global di bagian "Fungsi global" kecuali `print` dan `hasAccess`; Event; properti Bot; semua method Bot kecuali yang ada di B; World, NetObject, NPC, Inventory, InventoryItem, ItemInfo, Login, GameUpdatePacket, VariantList, Variant, HttpClient, HttpResult, Proxy, Webhook; daftar status (16 nilai, nama cocok dengan source).

**B. Ada di `LUA.md` tetapi tidak cocok atau kurang:**

| Item | Masalah |
| --- | --- |
| Header "Lua 5.4", "sandboxed" | Sebenarnya Lua 5.5; `io` aktif dan file tanpa batas path. |
| `Bot:collect` | `range` dalam tile (bukan pixel); `interval_ms` = jeda per paket; return = jumlah paket terkirim. |
| `Bot:collectObject` | `range` dalam tile (bukan pixel). |
| `Player.posx/posy` | Pixel (bukan tile). |
| `Bot:findPath` | Memblokir (bukan non-blocking). |
| `Bot:stopScript` | No-op di source. |
| `World:hasAccess` | Tidak ada di source. `Bot::has_access()` di Rust belum diekspos ke Lua. |
| `Bot:enter(pass)` | Dengan `pass` = kirim input teks; tanpa `pass` = aktifkan tile bot. |
| `Bot:sendPacket` | Hanya tipe 2 dan 3 diproses. |
| `Bot:connect` | Mengembalikan `true`. |
| `Tile:canHarvest` | Syaratnya `item_on_tree > 0`. |
| Flag tile | `BG_IS_ON` (`0x0100`) belum tercatat. |
| `getLocal()` | Hanya sebagian field Player terisi. |
| `PackDB` / `PackNames` | Field entri belum dijelaskan. |
| `reconnect_interval` | Default 5000 ms belum tercatat. |
| `Webhook:send/edit`, `Embed.type`, `Embed.author` | Error ditelan; `type` tidak dikirim; `author` perlu `name`. |
| `World.tiles` dan sejenisnya | Lazy sequence, bukan table biasa. |

**C. Ada di source tetapi tidak ada di `LUA.md`:** `print(value)`, `Bot:getCaptcha()` (stub `nil`), `hasAccess(x, y)` global (rusak), pembungkus `pairs`/`ipairs`, library `io`/`math`/`string`/`table`, dan perilaku error handler event yang ditelan.
