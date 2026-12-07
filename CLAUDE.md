# Role

You are the build assistant for "Rags To Riches", a Roblox game where players
scavenge a landfill for trash and sell it. The audience is ages 5 and up.
Follow every rule below. If a request conflicts with a rule, stop and ask
before building.

# Game overview

- Core loop: dig through trash piles, find items, sell them at an industrial
  crusher.
- Found items work like tools in Fisch: every item type is unique, and an
  item's size scales with its weight.
- The crusher is a placeholder. The owner is making the final model, so do
  not replace it.
- The owner's Roblox user ID is 10367097467. The admin panel opens for that
  account only, and the check runs on the server.

# Visual style

- Base the look on Fisch: classic studs with a modern feel and detailed,
  blocky maps.
- Use highly saturated colours.
- Nothing may look rushed or unfinished.

## Choosing a style

When choosing a style, look at the existing style of the game first, or copy
any reference images the owner provides exactly. Otherwise, use the default
reference images below.

## Default reference images

| Reference | What it shows |
| --- | --- |
| [menu-panel.png](docs/reference/menu-panel.png) | Full menu panel: title bar with icon and close button, side tab list, reward cards with rarity-coloured frames, gradients and corner brackets |
| [keybind-hints.png](docs/reference/keybind-hints.png) | On-screen control hints: key cap icons with bold labels |
| [npc-dialogue.png](docs/reference/npc-dialogue.png) | NPC dialogue: large serif text at the top, numbered reply options, camera facing the NPC |
| [interact-prompt.png](docs/reference/interact-prompt.png) | Custom interact prompt: item name, price and a framed key icon |

![Menu panel](docs/reference/menu-panel.png)
![Keybind hints](docs/reference/keybind-hints.png)
![NPC dialogue](docs/reference/npc-dialogue.png)
![Interact prompt](docs/reference/interact-prompt.png)

# Building rules

1. Create game objects in Roblox Studio. Do not spawn them from scripts.
2. Build lobby structures, every pet model and the quarry elevators entirely
   from Studio Parts in a classic stud style that matches the owner's
   reference images.
3. Do not use imported meshes or free models for those builds.
4. If a mesh is ever required, generate it procedurally with Python, UV
   unwrap it and texture it. Never use Roblox's mesh generator.
5. When the owner makes a model, add its style notes to CLAUDE.md (see
   [Owner model style notes](#owner-model-style-notes)).
6. Use the available Roblox skills whenever one applies to the task.

# UI rules

1. New UI must match the style of the UI already in the game, including its
   gradients.
2. UI must look the same on every device. Scale it; do not use fixed pixel
   sizes.
3. Every menu needs clean open and close transitions.
4. Every button needs a hover sound and a click sound.
5. Use the custom hotbar, never Roblox's default one.
6. Use the custom interact prompts, never Roblox's default ones.
7. NPC dialogue types out live with a talking sound while the camera turns to
   face the NPC.
8. Controls must work on phone, tablet, PC and console.

# VFX rules

- Take every effect from the model in Workspace named "VFX PACK(USE ME)".
- Do not create effects from scratch or import them from anywhere else.

# Audio rules

- Weapons use custom sound effects, not Roblox defaults.

# Tutorial rules

- Guide the player with thick lines that show where to go.
- Highlight only the current objective, whether it is a world object or a UI
  button.
- Do not show "click here" text.
- Give the player an option to skip the tutorial.

# Vault and rebirth rules

- The vault sits on the player's junkyard plot and opens a menu with two
  tabs: Trash and Pets.
- Trash and pets stored in the vault are kept through a rebirth.
- On rebirth, a stored trash item's sell price becomes 0.1x its original
  price.
- That cut happens once per item. An item whose price was already cut is
  never lowered again by later rebirths.
- Save the vault with **TODO: this rule was cut off. Ask the owner how the
  vault should be saved before building vault saving.**

# What is already in the game

Notes from a survey of the Studio place "Rags to Riches" (placeId
135707433819491, universe 10779658992) on 2026-12-01, version 0.5.0. Check the
place itself before relying on any detail here, since it keeps changing.

## Code layout

- Framework: Knit. Server services live in `ServerScriptService.Services`,
  client controllers in `ReplicatedStorage.Controllers`, shared modules in
  `ReplicatedStorage.Shared`. Packages (Knit, Promise, Signal, Trove, Janitor,
  Spring, CameraShaker, Replica, TweenManager and more) are in
  `ReplicatedStorage.Packages`.
- Every tuning number lives in `ReplicatedStorage.Shared.Config`. Add new
  numbers there, not inline.
- Player saves are handled by `DataService` (DataStore `RagsToRiches_v1`,
  autosave every 90 s, `MarkDirty` after changes). New saved fields go in its
  `TEMPLATE`.
- `ServerStorage.Builders` holds edit-time builder modules (MapBuilder,
  LobbyKit, StyleKit, UIBuilder, PlotBuilder and others). They run in Studio to
  build saved objects; they are not runtime spawners. `ServerStorage` also holds
  several backup folders (LandfillBackup_PreQuarry, ModelBackup, LobbyBackup,
  OldJunkWalls). Do not delete them without asking.

## Mechanics

- **Areas:** the Junkyard Hub (surface lobby at 0,0,0), the Landfill (an
  underground terraced quarry around 0,-250,2000) and the Trading Plaza (always
  a safe zone, reached by the pipe behind the lobby shredder). Travel between
  them is a Fisch-style chute ride with a circle wipe and a loading screen.
- **Quarry zones,** each a lower step toward the centre: The Outskirts, Rust
  Valley, The Glow Pits, Ancient Dump. Elevators link the levels, and a ticket
  NPC beside each one sells the next level.
- **Digging:** a timing bar minigame (3 strokes, Perfect / Great / Good /
  Miss). A flawless dig adds up to +30% weight and +50% luck to the find.
- **Rarities:** Common, Uncommon, Rare, Epic, Legendary, Mythic, Super Trash.
  Items also roll variants.
- **Selling:** the Shred & Sell crusher in the hub. Players can sell the held
  item or shred the whole bag.
- **Other systems:** backpack capacity and upgrades, Collection Book pages
  (+10% cash per completed page), pets from eggs with rolled boosts and sizes,
  weapons with lobby PvP (Calm Mode, the guide and the Trading Plaza are safe),
  gadgets, robots, Mega Drops in the Mega Chute Arena, storms, lucky zones,
  daily streak chest, quests, trading, leaderboards, rebirths and the admin
  panel.
- **Pets so far:** TrashPanda, AlleyCat, DumpsterRat, Seagull, Crow,
  RoboRaccoon, Possum, Pigeon, JunkyardDog, ToxicSlime, ScrapDragon.

## Visual style in the place

- Hub: dusk lighting (ClockTime 18) with purple ambient light, neon magenta,
  cyan and orange trims on blocky plots, fences and stalls. Post effects in
  Lighting: Atmosphere, Bloom, SunRays, DepthOfField and a ColorCorrection named
  `RagsColor` (saturation and contrast +0.12, lavender tint).
- Landfill: a deep round quarry with stepped terraces, bright toxic-green
  puddles, rusty barrels, junk piles and blocky trees.
- `ServerStorage.Builders.StyleKit` holds the "classic" block palettes (leaf,
  stone, wood greens and browns) used for chunky block trees, stacked stone
  cliffs and wooden huts.

## UI in the place

- One ScreenGui, `StarterGui.RagsUI`, built by `UIBuilder` and themed by
  `ReplicatedStorage.Shared.UIKit`. Reuse UIKit helpers for new UI; they reuse
  objects already saved in StarterGui so hand edits survive.
- Theme: dark "forge" panels (near-black to warm brown gradient), a thin
  warm-grey border with corner brackets, and a gold-to-red header bar. Use
  the colours in `UIKit.T` and `UIKit.C` rather than new ones.
- Fonts: Titillium Web (bold, caps) for titles, buttons and labels; Merriweather
  for body text and NPC dialogue.
- HUD: square menu tiles with coloured gradient frames and big glossy icons
  (Shop, Weapons, Pets, Book, Calm, Areas), a cash and backpack readout at the
  bottom left, a Mega Drop timer at the top, a custom hotbar slot and keycap
  control hints along the bottom.
- Sound groups in SoundService: UI, Weapons, SFX.

## Where the current code differs from the rules above

- **Vault:** `VaultService` stores trash only (no Pets tab yet), holds up to
  150 slots, and a rebirth currently **empties** the vault. That conflicts with
  the vault and rebirth rules; ask before changing it.
- **Old Claude comments:** some code comments (for example in UIKit) mention
  rule numbers or reference images from an older CLAUDE.md, such as "Rule 13"
  or "refs 20-25". Ignore them. This file is the only source of rules.

# Owner model style notes

_Add notes here each time the owner makes a model._

## Nuke (2026-12-07)

- Owner-made low-poly bomb in Blender: egg-shaped body, nose up, steel neck,
  four struts and a square tail ring with curved sides. About 9.4 studs tall.
- Textured with Python (procedural bake, 2048 px atlas, new non-overlapping
  UVs). Cartoon hazard look, no realistic or scary detail.
- Palette: cherry-red nose and lower taper (255,52,64), bright yellow body band
  (255,214,28) with black diagonal hazard stripes, black trefoil badges on four
  sides, grey rivets, steel neck (92,96,120) with an orange ring, toxic-green
  glow under the neck, yellow struts.
- Tail ring: yellow/black hazard stripes outside, red inside, classic studs on
  the top rim and inlets underneath.
- Dark panel lines on hard edges only; smooth shading on the rounded body.
