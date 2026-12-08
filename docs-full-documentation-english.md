<!--
 * Copyright (C) 2026 zsxydh
 * 
 * This program is free software: you can redistribute it and/or modify
 * it under the terms of the GNU General Public License as published by
 * the Free Software Foundation, either version 3 of the License, or
 * (at your option) any later version.
 * 
 * This program is distributed in the hope that it will be useful,
 * but WITHOUT ANY WARRANTY; without even the implied warranty of
 * MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.  See the
 * GNU General Public License for more details.
 * 
 * You should have received a copy of the GNU General Public License
 * along with this program.  If not, see <https://www.gnu.org/licenses/>.
 -->

# CodeBlock Mod — Full Documentation (English)

> Minecraft 26.2 / Fabric / Java 25 · In-game Blockly visual programming + Multi-Window Split-Screen
> Version: v0.1.1 (internal V3.41c) · Open Source: Gitee `zsxydh/CodeBlock-mod` · Website: codeblock.cc.cd

---

## Table of Contents

1. [Overview](#1-overview)
2. [Core Features](#2-core-features)
3. [Multi-Window System](#3-multi-window-system)
4. [Display Sources](#4-display-sources)
5. [Interactive Region Select](#5-interactive-region-select)
6. [Taskbar Grouping](#6-taskbar-grouping)
7. [AWA Mode](#7-awa-mode)
8. [Multi-Language System](#8-multi-language-system)
9. [Picture & Video Sources](#9-picture--video-sources)
10. [Block System](#10-block-system)
11. [API Reference](#11-api-reference)
12. [Build / Deploy / Push](#12-build--deploy--push)
13. [Project Structure](#13-project-structure)
14. [Known Pitfalls](#14-known-pitfalls)
15. [Development Rules](#15-development-rules)

---

## 1. Overview

CodeBlock Mod is an in-game visual programming mod for Minecraft 26.2 (Fabric, Java 25). Players place a "Code Block" in the world, right-click to open a Blockly editor (in external browser), compose logic with visual blocks, compile to Java code, and execute on a background daemon thread. Key features:

- **In-game programming**: No need to leave the game — right-click the block to open the Blockly editor
- **Multi-window split-screen**: Any number of independent OS windows real-time mirroring the game (3D world / HUD / any screen / custom images & videos)
- **Interactive region select**: WeChat-screenshot-style drag-to-select with 8-point warp deformation + free lasso cutout
- **Taskbar grouping**: Mini-windows can become independent app icons (Windows AppUserModelID), same-group auto-stack
- **Multi-language**: Editor + in-game 6-language full coverage (ZH/EN/RU/KO/AR/FR)
- **AWA mode**: Main window blacked out (input only), all visuals externalized to mini-windows

---

## 2. Core Features

### 2.1 Code Block

- Right-click after placement → auto-creates `CB_<id>.java` + opens browser editor
- Java primary path (system JDK or ECJ companion mod fallback) + DSL alternative
- Daemon thread execution — dead loops / long sleeps don't freeze the server main thread
- Watchdog: 10s CPU hog → WARN (never auto-terminate)
- Neighbor redstone change → 200ms debounce → auto re-run program
- Easter egg: mining block → "You Got Tricked" achievement + "Really?" + AWA prank

### 2.2 Redstone Model

- Redstone source gated by block state `ACTIVE` (no program = normal block, non-conductive)
- `getSignal`/`getDirectSignal` must return `be.getOutput(direction.getOpposite())`
- `cout`: `setOutput(dirOf(ch),v)` + `updateNeighborsAt` + `updateNeighbourForOutputSignal`

### 2.3 Command Editor

- Shares the same command execution path as the code block editor (`ctx.executeCommand`)
- Independent canvas, each retains its own content; command programs stored as `.cmdprog.json`
- Full command block mapping (weather/effects/teleport/ban etc. — 14 categories)

---

## 3. Multi-Window System

### 3.1 Window Management

- **Native OS windows**: GLFW-created, with title bar / draggable / resizable / closable
- **Cross-thread safe**: Script background thread only sets flags (pendingDestroy/pendingMove/pendingTaskbarGroup), main thread tickAll performs GLFW calls
- **Independent GL context**: Default `share=NULL` to avoid GL object ID namespace pollution
- **destroy must switch to window's own context** to delete its resources (deleting in main context may delete MC textures)
- **viewport sync every frame**: Must `glViewport(0,0,w,h)` after `makeContextCurrent`

### 3.2 Render Pipeline

- Quads use `GL_TRIANGLE_STRIP` (not FAN)
- Shaders must declare `#version 330 core` (MC 26.2 uses OpenGL 3.3 Core Profile)
- PBO async readback (screen/world mirror): dual-PBO alternating DMA, isomorphic to 26.2 official `GlCommandEncoder.copyTextureToBuffer`
- `GL_PIXEL_PACK_BUFFER` constant is in GL21 class
- `glReadPixels` row 0 = bottom of screen (GL native order), no flip → direct upload matches drawQuad UV(0,0) = window bottom → upright

---

## 4. Display Sources

| Source | Description | Mechanism |
|--------|-------------|-----------|
| `screen` | Real-time mirror of main screen (3D+HUD+any screen) | PBO async readback of full frame |
| `world` | Pure 3D world only (no HUD/screens) | PBO read at `GameRenderer.renderLevel RETURN` |
| `inventory` | Inventory/container screen layer | `ScreenLayerRenderer` offscreen + PIP 5-piece |
| `pause` | Pause menu screen layer | Same as inventory |
| `custom` | Any screen (class name match) | Simple name equalsIgnoreCase + Screen suffix auto-complete |
| `hud` | HUD close-up (hotbar/health/hunger/armor/XP) | `FilteredHudExtractor` whitelist pure-layer render |
| `snapshot` | Grab one frame then freeze | Sync screenshot |
| `region` | Selected region (UV sub-rectangle crop) | Reuses screen PBO + UV crop at draw time |
| `picture` | Custom image (res/pictures/) | ImageIO decode + window size follows image |
| `video` | Custom video (res/videos/) | JCodec 0.2.5 pure-Java mp4/H.264 decode |

### Region Effects

- **Rotation**: Any angle (vertex rotation; 0/90/180/270 presets + manual angle input)
- **Mirror**: Horizontal flip / vertical flip (UV axis flip, zero render cost)
- **Warp**: 8 control points Coons patch mesh deformation (4 corners + 4 edge mids, Bezier smooth)
- **Lasso**: Free-form selection (ear-clipping triangulation, inside=screen content, outside=window bg)

---

## 5. Interactive Region Select

### Flow

1. Editor toolbar "🔲 Select Region" → LocalServer `/regionSelect/start` → MC window brought to front
2. WeChat-style drag box → release → 8 control points + bottom toolbar
3. Toolbar: OK/Cancel/Rotate 90°/Mirror H/Mirror V/Warp(8pts)/Lasso
4. On confirm → params auto-fill blocks (region X/Y/W/H + effect rot/mirror + warp CSV + lasso CSV)

### Technical

- `RegionSelectScreen` extends Screen, `isPauseScreen=false` (world keeps rendering)
- 26.2 event signatures: `mouseClicked(MouseButtonEvent,boolean)`/`mouseDragged(MouseButtonEvent,double,double)`/`keyPressed(KeyEvent)`
- Render: `extractRenderState(GuiGraphicsExtractor,int,int,float)` (record-based)
- `ForegroundHelper`: FFM calls user32 `AttachThreadInput`+`SetForegroundWindow` to bring to front

---

## 6. Taskbar Grouping

- **AppUserModelID grouping**: Same group name = same AUMID = taskbar auto-stacks as one icon
- `TaskbarGroupHelper`: FFM COM calls `SHGetPropertyStoreForWindow`+`IPropertyStore::SetValue(PKEY_AppUserModel_ID)`
- AUMID format: `CodeBlockMod.<sanitized>.<hashCode>` (CJK → `_` + hashCode for collision avoidance)
- **Icon**: Default mod LOGO (classloader reads icon.png, cached); can set png/jpg file (res/icons/ relative or absolute); falls back to LOGO if not found
- **Value-level dedup**: Changing group name or icon re-applies immediately (only skips on identical value in loop)

---

## 7. AWA Mode

- **Launch parameter**: `--codeblock-AWA` (add to "Game/Program Parameters", not JVM args)
- **Effect**: Main window blacked out (input only), all visuals externalized to mini-windows
- **Window config** (built-in virtual script):
  - `codeblock_awa_world`(src world) / `codeblock_awa_hud`(src hud) / `codeblock_awa_inv`(src inventory) / `codeblock_awa_gui`(src custom+wildcard `*`) / `codeblock_awa_f3`(text-only window)
  - 2x2 grid layout, all always-on-top / non-closable / no-focus-stealing
- **Prank**: Editor selects "Mini Window Config" → `AwaPrank` brings to front / fullscreen / unblacks / red text + skin image + flashing → awards achievement
- **Guards**: No GL context (Vulkan backend) / resources not loaded / prank active → close all windows, restore main window

---

## 8. Remote Transfer Block

Zero-latency zero-attenuation wireless redstone relay block. Any RBT receiving redstone signal → broadcasts to all other RBTs same tick, signal strength never attenuates (always 15), no 15-block wire limit.

| Feature | Description |
|---------|-------------|
| Zero latency | Same game tick arrival |
| Zero attenuation | Output always 15 |
| Wireless relay | Any distance, no "wire limit" |
| Non-conductive | isRedstoneConductor=false, relays only |
| Mining FX | SoundType.METAL metal sound + particles |
| Texture | CAN bus industrial style (cream + olive + sky blue) |
| Obtain | Creative tab → functional blocks |

**Usage**: Place two RBTs → A connects redstone → B immediately outputs full 15 signal.

---

## 9. Multi-Language System

### Editor (6 languages)

- **Framework**: `I18N` module, dictionary + 3-level fallback (current → en → zh → key name)
- **Switch**: Toolbar dropdown selector, `?lang=xx` URL param + localStorage memory + page refresh
- **RTL**: Arabic auto `dir=rtl` + Tahoma font
- **Coverage**: Title / 17 toolbox category names / 14 right-click menu items / 28 status messages / save+compile output / rename area / new block labels
- **Block labels**: `Blockly.Msg["I18N_*"]` injection (write entries before defineBlocks, JSON uses `%{I18N_*}` references)

### In-Game (6 languages)

- **21 chat messages** + **3 screen titles** + **4 region-select hints + 9 toolbar buttons** via `Component.translatable` / `I18n.get`
- **6 lang files**: zh_cn / en_us / ru_ru / ko_kr / ar_sa / fr_fr (46 keys each, full coverage)
- MC translatable has no fallback — missing key shows key name — so all 6 languages fully populated

---

## 10. Picture & Video Sources

### Picture

- World save `res/pictures/` (sibling to program/media/icons, auto-created on world load)
- ImageIO decodes png/jpg → scale to 32x32 → upload texture → fill
- Window size auto-follows image resolution (capped 1600x900)
- Not found = blank window + log

### Video

- World save `res/videos/`, mp4/H.264
- **JCodec 0.2.5** (pure Java, no native deps, BSD, nested jar 2MB)
- `VideoPlayer`: daemon thread `FrameGrab.getNativeFrame()` per-frame decode → `ColorUtil.getTransform` to RGB → RGBA flip rows → single-slot `AtomicReference<Frame>` latest frame
- Loop = EOF → `seekToFramePrecise(0)`; non-loop end = freeze on last frame
- Window size auto-follows video first-frame resolution
- No audio (playAudio integration planned)

---

## 11. Block System

### Block Categories (17)

| Category | Colour | Contents |
|----------|--------|----------|
| [I/O] Inputs & Outputs | 230 | cin/cout/read input |
| [Exec] Commands & Checks | 45 | command/condition |
| [Var] Variables | 330 | var decl/assign |
| [Str] Strings | 160 | text ops |
| [Logic] Logic & Bitwise | 210 | negate/and/or/shift |
| [Loop] Loops & Flow | 120 | for/while/do-while/forever |
| [Math] Math | 230 | abs/sqrt/sin/cos/random etc. |
| [State] State & Timer | 290 | state get/set/timer/sleep |
| [Array1] String Arrays | 330 | array CRUD |
| [Array2] 2D Arrays | 330 | table ops |
| [Player] Player | 20 | player info/pos |
| [Func] Procedures | 350 | proc def/call |
| [Lib] Imports | 60 | 12 preset JDK classes + custom |
| [Chat] Console & Chat | 45 | chat/clickable link/sound/actionbar/title |
| [CMD] Command Blocks | 45 | weather/effects/teleport/ban etc. 14 categories |
| [Audio] Audio | — | play sound/stop |
| [Win] Mini Window Config | 330 | define window/mirror screen/region/effect/warp/lasso/picture/video/taskbar/blackout |

### Blockly Pitfalls

- `defineBlocksWithJsonArray` is pure JSON API — **init functions silently ignored** — JS logic must use `Blockly.Extensions.register`
- `Blockly.Msg` translations must be **string templates** (e.g., `DELETE_X_BLOCKS="Delete %1 blocks"`) — functions crash the built-in right-click menu `.replace`
- Only message/tooltip support `%{}` message references; `field_dropdown` options do not
- Shaders must declare `#version 330 core`

---

## 12. API Reference

### Window Management (ctx.*)

| Method | Description |
|--------|-------------|
| `defineWindow(id,w,h,x,y,closable,resizable,focusable)` | Define window |
| `closeWindow(id)` | Close window |
| `hasWindow(id)` | Query window existence |
| `moveWindow(id,x,y)` | Move window |
| `clearWindow(id)` | Clear screen |
| `setWindowText(id,text)` | Set text |
| `setWindowTextEx(id,text,fontSize,anchorX,anchorY,color,posX,posY)` | Full text config |
| `setBackgroundColor(id,r,g,b,a)` | Background colour |
| `setWindowSource(id,source,interval)` | Set display source |
| `setWindowRegion(id,x,y,w,h,interval)` | Region select |
| `setWindowRegionEffect(id,rotation,mirror)` | Region effect (stepping) |
| `setWindowRegionEffectDeg(id,degrees,mirror)` | Region effect (any angle) |
| `setWindowRegionWarp(id,csv)` | 8-point warp (CSV 16 values) |
| `setWindowRegionLasso(id,csv)` | Lasso (CSV 2n values) |
| `setWindowPicture(id,name)` | Show picture |
| `setWindowVideo(id,name,loop)` | Play video |
| `setWindowTaskbarGroup(id,group,iconPath)` | Taskbar grouping |
| `setSuppressMainRender(suppress)` | Main window blackout |
| `setSuppressWindow(id,suppress)` | Mini-window blackout |
| `setF3MainSuppressed(suppressed)` | Main F3 suppress |
| `windowShowF3(id,on)` | Mini-window F3 text |

### Redstone / State (ctx.*)

| Method | Description |
|--------|-------------|
| `cin(channel)` | Read input |
| `cout(channel,value)` | Write output |
| `getStateInt(key)` / `setState(key,value)` | Cross-tick state |
| `sleepTicks(n)` | Cooperative wait (skip N ticks) |
| `getF3Text()` | F3 debug text |
| `sendMessage(text)` | Chat message |
| `sendClickable(text,url)` | Clickable link |
| `playSound(sound)` | Play sound |

---

## 13. Build / Deploy / Push

### Manual Build

```powershell
Set-Location 'D:\CodeBlockMod-26.2'
.\gradlew.bat build --no-daemon --console=plain -x test
```

- **Must use `--no-daemon`**: daemon inherits output pipe handle → command hangs (default 3h)
- JDK25 `E:/jdk-25/jdk-25.0.1+8` + Gradle 9.5 `E:/gradle-9.5/gradle-9.5.0`

