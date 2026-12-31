*by Gpssickle! :D*

---
idk links

[HBSS_C](https://github.com/hm5650/HBSS_C/tree/main)

[Sand](https://github.com/hm5650/Sand/blob/main/README.md)

It's also available in scriptblox :3
[![Reviewed on ScriptBlox](https://scriptblox.com/badge/Universal-Script-Gravel-240724)](https://scriptblox.com/script/Universal-Script-Gravel-240724)

<h1 align="center">Gravel.cc</h1>

![Gravel :D](https://i.imgur.com/T8azxCr.png)

<p align="center">A "simple" .lua script that you guys would definitely like! Called "Gravel.cc" or "G.cc" or something</p>

*(Formerly "HBSS")*

---

This is the official repository for Gravel.cc!

Im mostly active on [YOUTUBE](https://youtube.com/@gpssickle?si=H0dugKCbTpV_yGK7) or [SCRIPTBLOX](https://scriptblox.com/u/Gpssickle) if you guys want to see my random scripts :3

**⚠ Warner**: Gravel.cc is still underdevelopment so elements/feats can change or become missing/unavailable & bugs can occur.

---

# Loading G.cc

![Loader](https://raw.githubusercontent.com/hm5650/HBSS/refs/heads/main/assets/imgs/uhhhidkkk.png)

When executing the loadstring, you'll get these '3' buttons:

---

<img src="https://i.imgur.com/aFTF0OI.png" width="30" alt= "desc">
"LEGACY VERSION"

---

<img src="https://i.imgur.com/zfdignn.png" width="30" alt= "desc">
"NEW VERSION"

---

<img src="https://i.imgur.com/zfdignn.png" width="30" alt= "desc">
"TESTING VERSION"

---

you could either choose a more deprecated version of Gravel.cc or a new & updated version... or even a buggy one

# Loadstrings

Raw Loadstring:

*(Cached by GitHub.)*

```lua
local url = "https://raw.githubusercontent.com/hm5650/HBSS/refs/heads/main/HBSS.lua"

local req = request or http_request or (syn and syn.request)
local data
if req then
	local res = req({
		Url = url,
		Method = "GET"
	})
	if res and res.Body then
		data = res.Body
	end
else
	pcall(function()
		data = game:HttpGet(url)
	end)
end
if data then
	loadstring(data)()
else
	warn("gravel.cc phailed to load :(")
end
```

---

API Loadstring:

*(Bypasses GitHub cache.)*

```lua
local a,b,c,g="/hm5650/HBSS/","/HBSS.lua",".github","https://"
local d=request({Url=`{g}api{c}.com/repos{a}contents{b}`,Headers={Accept=`application/vnd{c}.VERSION.raw`}})
if d.StatusCode~=200 then
    d.Body=game:HttpGet(`{g}raw{c}usercontent.com{a}refs/heads/main{b}`)
end
local e,f=loadstring(d.Body)
if not e then warn(f) else e() end
```

---

# Tabs TL;DR

A quick-references of features that Gravel.cc has :p

---

_Features also have symbols_

`↳` - Sub-feature from a main-feature

`⇵` - Sub-feature communicates to sub-feature

`◇` - Feature is saved by the local config or per-game config

`◆` - Feature is saved by the global config

`❖` - Feature isn't compatible by save/loads, it doesn't mean it's broken

`⚠` - Feature is unsafe, risky, buggy in certain conditions

`■` - Feature is experimental

---

Tabs are grouped into **Gravel**, **Combat**, **Player** and **Extras**.

---

# Gravel

## HomeTab

- Guide to the symbols, your build (Release / Testing), support links, gallery & about
- Eel Slap (hold and drag to scrub) & Keep Monitor

## MainTab

- Startup Hook Delay, Client AntiKick + status
- Targeting - TeamTarget (pick several), Specific Teams, TargetType, GetTarget (combine priorities), Targetseen Switch Rate
- Target Filters - Blacklist, Ignore Friends / Teammates / Forcefield / Translucent (+ cap) / Dead (+ Death Scoper)
- Wallcheck Filter - Ignore No-Collision / Unanchored / Thin (+ cap) / Material
- FOV - Fov Mode, Touch Cursor, Block Other Interactions, X & Y axis, Calculation Rate, Reset Pos
- Keybinds - custom key per feature, Aim Bind + Panic key

## RuntimeTab

- Runtime Profile (Automatic / Manual) & Perf Monitor with levels, target FPS, game tracing
- Spike Detector + notifications, Tune Internals
- Updaters - speeds & paragraph refresh rate
- Cache - cleaners, GC goal & step, clean now
- Task Manager - stop idle features, stop/slow tasks, resume all
- Loading - Auto-skip, Rectculling, Preloading, Prewarm, Frame Budget

## HUDTab

- AimButtons - mobile hold buttons for Require AimKey features (drag one onto another to group), draggable, size, reset
- Theme, UI Animation, music reaction + method, backdrop FPS, transparency, notifications, tag TextCursors
- Indicator UI - draggable, always visible, size, reset
- Mobile Controls - dynamic layout, joystick & jump button size, edit, reset
- QuickToggles - selection, draggable, size, reset

## ConfigTab

- New / Load / Overwrite / Delete saves, Restore Files
- Autoload per game
- Import / Export config (JSON)
- Global Config - Autosave, Save, Reload, Restart
- Danger Zone - Destroy Me, Rebuild

---

# Combat

## VisualsTab

- ESP Master - Hertz, Recalibration Drawing Offset, Max Distance, Scoper, Target, Distance Check, team colors, health colors
- ESP Components - Highlight, Text, Box, Health, Head Dot, Skeleton, Chams, Tracer, Offscreen Arrows
  - ESP Method: CoreGui or Drawing.New
  - Chams Method: BoxHandle or Viewport (real body thru walls)
  - Tracer start position & targets-only, arrow size & radius
- Minimap ■
  - No Viewport (dots) or Viewport (whole map), with UAV / Vector themes
  - Vector Prediction, Skip Unanchored / Transparent
  - Size, Range, Map AutoRotate (N/S/E/W compass), draggable + reset position
- Scene - Brightness, ClockTime, Skybox Changer, FOV
- Colors/Alpha - ESP, Minimap, FOV rings & visualizers (+ shapes/materials)

## AntiAimTab

- Modes - Raycast / Above Player / Behind Player / Orbit (+ settings)
- Sync - No PostSimulation / PostSimulation
- Prediction, Flicker (+ interval), Aura (+ radius & visualizer)
- SpinBot

## AimbotTab

- Require AimKey, WallCheck, 360, Target Part, Jitter, Strength, Prediction, Bullet Prediction, Hertz, FOV, Range
- Aim Method - CFrame / MouseMoveRel / AutoRotate

## TriggerbotTab

- Require AimKey, WallCheck, 360, Target Part, FOV, Range, Shoot Chance, Reaction Time, Shoot Delay, PressDown

## SilentAimTab

*(HB & HK are now ONE tab!!)*

- Aim Methods - Raycast / FireServer / InvokeServer / Mouse.Hit / TaskSheduler (formerly CFrameCam) / Hitbox
- Cam Method for TaskSheduler - CFrame / MouseMoveRel
- Require AimKey, WallCheck, WallBang (+ Max Phases), Bullet Teleport, 360 Mode
- User Check (+ radius), Hitbox Transparency, Hit & Headshot Chance, Prediction, Bullet Prediction, Jitter, Responsiveness, RenderStep Priority
- Remote Interceptor - Remote Gestalt + Detected Remotes

## GunModsTab

- Quick Mods + Param Editor
- Dictionary for custom param names
- Deep Scan (auto or manual) & detection settings

## HitboxTab

- Hitbox Size, Target Part, Hit Chance, Headshot Chance, Visualizer
- User Check (+ radius & update rate)

## ReachTab

- Reach Type & Method (TouchTransmitter / Size / Remote)
- Distance, Remote Gestalt & Args, Visualizer, Auto Activate + delay

---

# Player

## ClientTab

- Noclip, Flight, Walkspeed & Jumppower - each with multiple methods
- Infinite Jump, Gravity, HipHeight, Truss, Airwalk
- Auto Respawn (CFrame / Motor / Part)

## WorldTab

- ProximityPrompt mods, X-Ray + blacklist
- Interactions - Fire All / Loop Fire All, Interaction Aura

## FarmTab

- AutoFarm - Align Part, Max Range, Distance, Vertical Offset
- Cframe View + Zoom

---

# Extras

## MiscTab

- Panic button, Custom Camera Zoom, BHop, Freecam, WallOver, Camera Noclip
- Anti-Recoil - Recoil Compensation, CFrame / MouseMoveRel method, Require AimKey
- AntiAfk + GPU saver while idle
- Banish - Players/NPCs, Seek, Prediction, Ignore Sitting

*- Script Buttons (pls ignore): badapple, bringparts, Brick.cc, cookie, invistool, iwanttobanishthisspecificplayer*

## ServerTab

- Server Hop, Join by JobId, Rejoin, copy server JobId
- Detect Staffs - Notify / Join / Panic / Unload Gravel, Min Group Rank
- FakNet - Desync, Hide Me, Position Delay, Position Stutter, Auto Replication, Anchor Me, Network Visualizer
- Backtracking ■ - Backtrack Time, Visualizer (see-thru walls toggle). Only lands hits in games that accept slightly old positions

## BGMTab

- Music player - add/delete tracks, shuffle, volume, pitch
- Extra sound options with range, 3D sound & custom IDs

## DevTab

- Executor & Game Compatibility, stats
- Console output, Lua code runner, Runtime Profiler
- Utilities

## InfoTab

- Guides, credits & Updatelog
- Copy this README

---

## Default Keybinds

*(changeable in MainTab)*

| Key | Feature |
|-----|---------|
| End | Panic |
| Right Mouse | Aim Bind (hold, for Require AimKey) |
| R | SilentAim |
| Q | Aimbot |
| F | AutoFarm |
| L | AntiAim |
| J | FakNet |
| X | TriggerBot |
| V | BHop |
| P | Freecam |
| G | Hitbox |
| Z | ESP |
| N | ClientMods |
| K | GunMods |
---

## Quick Notes

- Semi-universal, works on most generic shooters, not all games
- Keyless & free & open source
- Some features depend on your executor (unsupported ones are locked)
- GunMods only works if the gun's stats live on the client
- Not ban-proof or bug-proof!!

---

**Gravel.cc:**

<details>
  <summary>Active Tabs</summary>

  1. HomeTab
  2. MainTab
  3. RuntimeTab
  4. HUDTab
  5. ConfigTab
  6. VisualsTab
  7. AntiAimTab
  8. AimbotTab
  9. TriggerbotTab
  10. SilentAimTab
  11. GunModsTab
  12. HitboxTab
  13. ReachTab
  14. ClientTab
  15. WorldTab
  16. FarmTab
  17. MiscellaneousTab
  18. ServerTab
  19. BGMTab
  20. DeveloperTab
  21. InformationTab
</details>

<details>
  <summary>Unactive Tabs</summary>

  1. BotTab
</details>

<details>
  <summary>Files</summary>

  >Executor Workspace - your injector's workspace :p
  
  V
  
  >Gravel_Saves - stores .JSON Save files here! so as config.cfg
  
  V
  
  >assets - stores .MP3 files & memory.json.. So as the trashbin folder called G_bin which trashed deleted per-game save files and can be restored later till 60s
  
  V
  
  >imgs - stores a bunch of images
  
  V
  
  >gallery - stores sum of my art
</details>

---

***Gpssickle:***

<details>
  <summary>Links</summary>

  1. [YouTube; Main Channel](https://youtube.com/@gpssickle?si=9bBIhhY7-nt2Ot7J)
  2. [YouTube; Second Channel](https://www.youtube.com/@gpszickle)
  3. [RScripts](rscripts.net/@Gpssickle)
  4. [Scriptblox](https://scriptblox.com/u/Gpssickle)
  5. [Roblox](https://www.roblox.com/users/8517361356/profile)
</details>

---

## Gallery

random art that appears when I'm bored :7

---

<img src="https://i.imgur.com/6ns17nM.png" width="200" alt= "coolart">
<img src="https://i.imgur.com/VYd7IcR.png" width="200" alt= "anothercoolart">
<img src="https://i.imgur.com/tk1YXYL.png" width="200" alt= "anotheranothercoolart">
<img src="https://i.imgur.com/i3GLMLs.png" width="200" alt= "anotheranotheranothercoolart">
<img src="https://i.imgur.com/yGHxiTq.png" width="200" alt= "anotheranotheranotheranothercoolart">
<img src="https://raw.githubusercontent.com/hm5650/HBSS/refs/heads/main/assets/imgs/gallery/imgravel.png" width="200" alt= "anotheranotheranotheranotheranothercoolart">
<img src="https://raw.githubusercontent.com/hm5650/HBSS/refs/heads/main/assets/imgs/gallery/randomrender.png" width="200" alt= "anotheranotheranotheranotheranotheranothercoolart">


pretty cool art right :3

---

<img src="https://i.imgur.com/ORn8h9o.png" width="100" alt= "colonthree">

<p align="center">
  <i>"shi over 40k lines long or sum"</i><br>
         - Gpssickle
</p>
