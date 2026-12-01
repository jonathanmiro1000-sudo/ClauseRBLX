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

# Owner model style notes

_None yet. Add notes here each time the owner makes a model._
